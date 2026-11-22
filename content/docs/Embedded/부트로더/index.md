---
title: 부트로더
date: 2026-11-17
categories:
  - Embedded
tags:
  - bootloader
  - boot
  - TI
---

## 1. 소개

이 글은 임베디드 시스템에 전원이 인가된 뒤 프로그램이 실행되기까지의 과정, 즉 부팅(Booting)과 부트로더(Bootloader)의 기본 개념을 설명합니다. 이 글은 TI의 *TMS320C6000 Assembly Language Tools v8.2.x User's Guide*(SPRUI03B) 3장 *Program Loading and Running*을 기반으로 작성되었으며, secondary bootloader와 boot table 내용은 *TMS320C28x Assembly Language Tools v17.6.0.STS User's Guide*(SPRU513N) 3장을 함께 참고했습니다.

부트로더 시리즈의 첫 글로, 로딩(Loading)의 정의, 프로그램이 거치는 3가지 주소, 부트 단계, 부트로더가 하는 일, 진입점(Entry Point)을 다룹니다. XIP와 Copy-to-RAM의 선택 기준과 구현 방법, 부트 이미지 형식, 디바이스별 ROM bootloader, secondary bootloader 작성은 차후 다른 글을 통해 정리할 예정입니다.

## 2. 리셋 직후 CPU가 아는 것과 모르는 것

**리셋 직후 CPU가 아는 것은 첫 명령어를 가져올 위치 하나입니다.**

이 위치를 reset vector라고 부르며, CPU는 리셋되면 이 고정된 위치를 참조해 실행하도록 하드웨어로 설계되어 있습니다. CPU는 그 위치에 무엇이 있는지 판단하지 않습니다. 무엇을 둘지는 칩의 메모리 맵이 정하며, 부트로더를 내장한 디바이스는 이 위치를 칩 내부의 boot ROM에 둡니다. 예를 들어 TMS320F28335의 reset vector는 boot ROM 안의 0x3F FFC0에 있으며, boot ROM에서 부트 과정을 시작하는 함수를 가리킵니다(SPRU963A). 이 위치와 그 안의 코드는 제조 시 정해지므로 사용자가 바꿀 수 없습니다.

**반면 CPU는 다음을 알지 못합니다.**

- 실행할 애플리케이션이 어디에 있고, 크기가 얼마인지
- 외부 메모리를 어떻게 설정해야 접근할 수 있는지
- 실행에 사용할 메모리(RAM)에 무엇이 들어 있는지

마지막 항목이 부팅이 필요한 이유입니다.

> Consider an embedded device for which the program's load image is burned onto EPROM/ROM. Variable data in the program must be writable, and so must be located in writable memory, typically RAM. However, RAM is volatile, meaning it will lose its contents when the power goes out. — SPRUI03B, *Load and Run Addresses*

RAM은 휘발성 메모리이므로 전원이 꺼지면 내용을 잃습니다. 전원이 인가된 직후 RAM의 내용은 정의되지 않으며(undefined), 프로그램은 Flash나 ROM 같은 비휘발성 메모리에 있습니다. 초기값을 가진 변수도 마찬가지입니다. 변수는 값을 써야 하므로 RAM에 위치하지만, 그 초기값은 비휘발성 메모리에 따로 저장되어 있어야 합니다.

**전원이 인가된 시점에 RAM에는 프로그램도, 변수의 초기값도 없습니다.**

## 3. Loading

프로그램을 실행하려면 먼저 프로그램을 대상 메모리에 올려야 합니다. 이 과정을 로딩(Loading)이라고 합니다.

> Loading is the process of preparing a program for execution by initializing device memory with the program's code and data. — SPRUI03B, *Loading*

로딩은 디바이스 메모리를 프로그램의 코드와 데이터로 초기화하여 실행을 준비하는 과정입니다. 여기서 초기화되는 대상은 코드나 데이터가 아니라 **메모리**입니다. C 런타임이 수행하는 전역 변수 초기화와는 다른 개념이며, C 런타임 초기화는 차후 [`_c_int00` 글](/docs/embedded/_c_int00---main-호출-이전-c-환경-구축/)에서 다룹니다.

로딩을 수행하는 주체를 로더(Loader)라고 합니다. 로더는 프로그램이 시작되기 전에 메모리에 load image를 구성합니다. load image는 실행 전 메모리에 놓인 프로그램의 코드와 데이터를 의미합니다. 즉, load image는 어딘가에서 옮겨 오는 파일이 아니라 로딩이 끝난 뒤 메모리에 만들어진 결과입니다.

SPRUI03B는 프로그램을 로드하는 방법으로 다음 네 가지를 제시합니다.

1. **디버거:** 호스트에서 실행되는 CCS 같은 디버거가 JTAG 인터페이스를 통해 load image를 대상 메모리에 직접 씁니다.
2. **EPROM 기록:** load image를 EPROM 모듈에 기록합니다. 이때 hex converter가 object 파일을 EPROM programmer에 맞는 형식으로 변환합니다.
3. **Bootstrap loading:** 디바이스가 전원 인가 후 스스로 로딩을 수행합니다. 줄여서 bootloading이라고 부릅니다.
4. **다른 프로그램:** 디바이스에서 실행 중인 프로그램이 load image를 만들고 제어를 넘깁니다. 운영체제가 있다면 운영체제가 이 역할을 할 수 있습니다.

SPRUI03B는 1번을 일반적인 임베디드 개발 환경으로, 3번을 일반적인 임베디드 시스템의 초기화 방식으로 설명합니다. 부트로더는 3번 방식에서 로딩을 수행하는 프로그램입니다.

> The program code and data may be stored in ROM or FLASH memory. At power-on, an on-chip bootloader (the primary bootloader) built into the device hardware starts automatically. — SPRUI03B, *Bootstrap Loading*

전원이 인가되면 디바이스 하드웨어에 내장된 on-chip bootloader가 자동으로 시작되며, SPRUI03B는 이를 primary bootloader라고 부릅니다. primary bootloader 이후의 부트 단계는 뒤에서 다룹니다.

## 4. 부팅이 해결해야 하는 문제

### Load 주소와 Run 주소

> The load address is the location of an object in the load image.
> The run address is the location of the object as it exists during program execution.
> — SPRUI03B, *Load and Run Addresses*

Load 주소는 load image 안에서 객체가 놓이는 위치이고, Run 주소는 프로그램이 실행되는 동안 객체가 존재하는 위치입니다. 여기서 객체(object)는 섹션, 함수, 데이터 등 메모리의 한 덩어리를 의미합니다. 두 주소는 링커 명령 파일로 지정되며, object 파일에 기록됩니다.

두 주소는 같을 수도, 다를 수도 있습니다.

- **같은 경우:** 프로그램 코드와 *.const* 같은 읽기 전용 데이터가 대표적입니다. 프로그램은 load 주소에서 값을 바로 읽습니다.
- **다른 경우:** *.data* 같은 쓰기 가능한 데이터가 대표적입니다. *.data*의 초기값은 ROM에 놓이고, 사용 전에 RAM으로 복사됩니다. 이 복사를 누가, 언제 하는지는 [`_c_int00` 글](/docs/embedded/_c_int00---main-호출-이전-c-환경-구축/)에서 다룹니다.
- **초기값이 없는 섹션:** *.bss*는 load할 데이터가 없으므로 load 주소와 run 주소가 같은 것으로 간주됩니다. 두 주소를 다르게 지정하면 링커는 경고를 출력하고 load 주소를 무시합니다.

> Any references to the section (such as references to labels in it) refer to its run address. — SPRUI03B, *Load and Run Addresses*

링커는 섹션 안의 모든 심볼을 **run 주소**로 확정합니다. 다른 코드가 이 섹션의 함수를 호출하거나 변수에 접근하는 명령은 모두 run 주소를 사용하도록 링크됩니다. 따라서 **load 주소와 run 주소가 다른 섹션**은 첫 참조가 일어나기 전에 run 주소로 복사되어 있어야 합니다.

**이 복사는 run 주소를 따로 지정했다고 해서 자동으로 일어나지 않으며, 애플리케이션이 명시적으로 수행해야 합니다.**

[TI Linker Command File Primer](/docs/embedded/ti-linker-command-file-primer/)의 *.TI.ramfuncs* 예제가 이 경우입니다. *.TI.ramfuncs*는 load 주소를 *FLASHD*에, run 주소를 *RAML0*에 두며, 애플리케이션이 `memcpy`로 *FLASHD*의 내용을 *RAML0*으로 복사한 뒤에 사용합니다.

### 그 자리에서 실행할 것인가, 복사해서 실행할 것인가

부팅이 해결해야 하는 문제는 비휘발성 메모리에 있는 프로그램을 실행 가능한 상태로 만들고, 진입점으로 제어를 넘기는 것입니다. 여기에는 두 가지 해법이 있습니다. 두 해법의 선택 기준과 구현 방법은 다음 글에서 다룹니다.

- **XIP(Execute In Place):** 비휘발성 메모리에 있는 코드를 그 자리에서 실행합니다. load 주소와 run 주소가 같습니다.
- **Copy-to-RAM:** 비휘발성 메모리의 내용을 RAM으로 복사한 뒤 실행합니다.

SPRUI03B의 링커 장은 load 주소와 run 주소를 다르게 두는 예(copy-to-RAM)로, 느린 외부 메모리에 load되어야 하는 코드를 빠른 메모리에서 실행하는 경우를 듭니다. 복사를 부트로더가 하는지 애플리케이션이 하는지는 아래의 세 가지 주소로 구분할 수 있습니다.

### Boot, Load, Run 주소

부트로더가 프로그램을 복사하는 경우, 주소가 하나 더 등장합니다.

> The boot address of a bootloaded object is where its raw data exists in ROM before power-on. — SPRUI03B, *Boot, Load, and Run Addresses*

Boot 주소는 전원이 인가되기 전 raw data가 ROM에 존재하는 위치입니다. 세 주소를 정리하면 다음과 같습니다.

| 주소   | 의미                                | 정하는 곳             | object 파일 기록 |
| ---- | --------------------------------- | ----------------- | ------------ |
| Boot | 전원 인가 전 raw data가 비휘발성 메모리에 있는 위치 | 부트로더와 프로그램 사이의 약속 | X            |
| Load | 로더가 raw data를 놓는 위치               | 링커 명령 파일          | O            |
| Run  | 실행 중 객체가 있어야 하는 위치                | 링커 명령 파일          | O            |

> The boot address is not controlled by the linker command file or recorded in the object file; it is strictly a convention shared by the bootloader and the program. — SPRUI03B, *Boot, Load, and Run Addresses*

Boot 주소는 링커가 관리하지 않습니다. 링커가 정하는 것은 load 주소와 run 주소까지이며, raw data를 비휘발성 메모리의 어디에 둘지는 부트로더와 프로그램이 약속한 위치를 따릅니다.

![Boot, Load, Run 주소와 복사 담당](boot_load_run.svg)

세 주소 사이의 복사는 담당이 나뉩니다.

- **Boot → Load: 부트로더** </br>
  부트로더는 boot 주소의 raw data를 load 주소로 복사하고, 진입점으로 분기합니다. 부트로더가 다루는 것은 boot 주소와 load 주소뿐이며, run 주소에는 관여하지 않습니다.
- **Load → Run: 애플리케이션** </br>
  애플리케이션은 링커가 만든 심볼을 따라 run 주소에 접근합니다. load 주소와 run 주소가 다른 섹션은 애플리케이션이 명시적으로 복사합니다. `_c_int00` 같은 시작 코드도 애플리케이션에 포함됩니다.

대부분의 섹션은 load 주소와 run 주소가 같습니다. 이 경우 부트로더가 load 주소에 복사를 마친 시점에 섹션은 이미 run 주소에 있으므로, 애플리케이션이 추가로 복사할 것이 없습니다.

세 주소가 모두 같을 수도 있습니다. SPRUI03B는 *.const* 데이터를 흔한 예로 듭니다. 이 경우 부트로더와 애플리케이션 모두 복사하지 않으며, 데이터는 비휘발성 메모리에 놓인 그대로 사용됩니다.

## 5. 부트 단계

> The details of bootstrap loading (bootloading) vary a great deal between devices. Not every device supports every bootloading mode, and using the bootloader is optional. — SPRUI03B, *Bootstrap Loading*

부트로딩의 세부 동작은 디바이스마다 크게 다릅니다. 모든 디바이스가 모든 부트로딩 방식을 지원하지는 않으며, 부트로더 사용도 필수가 아닙니다. 앞에서 본 것처럼 디버거나 실행 중인 다른 프로그램이 로딩을 수행할 수도 있습니다. 디바이스가 지원하는 부트로딩 방식과 사용 방법은 해당 디바이스의 데이터시트에서 확인해야 합니다. 이 글에서는 부트 단계가 어떻게 나뉘고 제어가 어떤 순서로 넘어가는지를 설명하며, 디바이스별 ROM bootloader의 상세 동작은 차후 다른 글에서 다루겠습니다. 

### Primary Bootloader

> The primary bootloader is typically very small and copies a limited amount of memory from a dedicated location in ROM to a dedicated location in RAM. — SPRUI03B, *Bootstrap Loading*

primary bootloader는 디바이스 하드웨어에 내장되어 전원 인가 시 자동으로 시작되는 부트로더입니다. 칩 내부 ROM에 제조 시 기록되므로 사용자가 바꿀 수 없습니다. SPRUI03B는 primary bootloader가 보통 매우 작으며, ROM의 정해진 위치에서 RAM의 정해진 위치로 제한된 양의 메모리를 복사한 뒤 프로그램으로 제어를 넘긴다고 설명합니다.

세부 동작은 디바이스마다 다릅니다. 일부 디바이스의 primary bootloader는 I/O 주변장치로부터 프로그램을 받아 부팅하거나, 메모리 컨트롤러의 파라미터를 설정하는 등 복잡한 기능을 갖습니다.

**primary bootloader가 항상 복사를 수행하는 것은 아닙니다.** 복사 없이 정해진 주소로 분기만 하는 경우도 있습니다. 주변장치에서 프로그램을 받아 적재하는 경우와 분기만 하는 경우를 글 뒤 TMS320F28335의 boot ROM으로 확인합니다.

### Secondary Bootloader

> For many programs, the primary bootloader is not capable of loading the entire program, so these programs supply a more capable secondary bootloader. — SPRU513N, *Bootstrap Loading*

많은 프로그램에서 primary bootloader만으로는 프로그램 전체를 적재할 수 없습니다. 이런 프로그램은 더 많은 기능을 가진 secondary bootloader를 함께 제공합니다. secondary bootloader는 칩에 내장된 것이 아니라 프로그램과 함께 제공되는 부트로더입니다.

제어는 다음 순서로 넘어갑니다.

1. 전원이 인가되면 primary bootloader가 시작됩니다.
2. primary bootloader가 secondary bootloader를 load하고 제어를 넘깁니다.
3. secondary bootloader가 프로그램의 나머지를 load하고 제어를 넘깁니다.

> There can be any number of layers of bootloaders, each loading a more capable bootloader to which it transfers control. — SPRU513N, *Bootstrap Loading*

부트로더 단계의 수에는 제한이 없으며, 각 단계는 더 많은 기능을 가진 다음 부트로더를 load하고 제어를 넘깁니다.

> The bootloader routine is a normal function, except that it executes before the C environment is set up. — SPRU513N, *Bootloader Routine*

부트로더 루틴은 일반 함수와 같은 형태이지만, C 실행 환경이 준비되기 전에 실행된다는 점이 다릅니다. 따라서 C 스택을 사용할 수 없고, 아직 load되지 않은 함수를 호출할 수 없습니다. C 실행 환경은 부트로더가 제어를 넘긴 뒤 애플리케이션의 `_c_int00`이 준비합니다.

### Boot Table

> The hex converter assumes the secondary bootloader is of a particular format. The hex converter's model bootloader uses a boot table. — SPRU513N, *Secondary Bootloader*

hex converter는 secondary bootloader가 특정 형식을 따른다고 가정합니다. 이 모델 부트로더(model bootloader)가 입력으로 사용하는 데이터를 boot table이라고 합니다. boot table은 table 안에 담긴 데이터 블록을 지정된 목적지 주소로 복사하도록 지시하는 레코드로 구성됩니다.

> You can use whatever format you want, but if you follow this model, the hex converter can create the boot table automatically. — SPRU513N, *Secondary Bootloader*

**boot table 형식을 반드시 따라야 하는 것은 아닙니다.** 부트로더가 읽는 형식과 이미지에 기록된 형식이 같기만 하면, 형식은 자유롭게 정할 수 있습니다. TI의 모델을 따르면 hex converter가 boot table을 자동으로 만들어 주기 때문에, 대부분은 TI의 모델 형식을 따르는 것으로 알고 있습니다. 

SPRU513N에 설명된 C6000의 boot table은 다음과 같이 구성됩니다.

|위치|내용|
|---|---|
|Header|복사를 마친 뒤 분기할 주소 (4 bytes)|
|섹션 레코드 (반복)|섹션 크기 (4 bytes), 복사 목적지 주소 (4 bytes), raw data, 패딩 (0~3 bytes)|
|종료 블록|0으로 채워진 4 bytes|

SPRUI03B의 hex converter 장에 따르면, hex converter는 각 섹션 레코드의 목적지 주소에 링커가 정한 섹션의 load 주소를 넣습니다. 즉, boot table을 읽는 부트로더가 수행하는 복사는 앞에서 본 Boot → Load 복사입니다. 헤더의 분기 주소는 진입점(entry point)이며, 진입점은 뒤에서 다루고, boot table의 상세 형식과 생성 방법은 차후 다른 글에서 다룰 예정입니다.

하지만, 모든 시스템이 primary bootloader, secondary bootloader, 애플리케이션의 세 단계를 모두 갖지는 않습니다. primary bootloader가 바로 애플리케이션으로 제어를 넘기는 구성도 있고, 개발 중에는 부트로더 없이 디버거가 프로그램을 load하기도 합니다.

## 6. 부트로더가 하는 일

부트로더가 하는 일은 디바이스와 구성에 따라 다르지만, 앞선 내용을 정리하면 다음 세 가지입니다.

### 하드웨어 설정

부트로더는 프로그램을 복사하기 전에, 프로그램이 놓일 메모리에 접근할 수 있는 상태를 만들어야 합니다.

> The detailed operation of the primary bootloader is device-specific. Some devices have complex capabilities such as booting from an I/O peripheral or configuring memory controller parameters. — SPRUI03B, *Primary Bootloader*

SPRUI03B는 일부 primary bootloader가 메모리 컨트롤러의 파라미터를 설정하는 기능을 갖는다고 설명합니다. 외부 메모리처럼 설정 전에는 접근할 수 없는 메모리에 프로그램을 적재하려면, 이 설정이 복사보다 먼저 이루어져야 합니다.

### 이미지 적재: Boot → Load

부트로더는 boot 주소에 있는 raw data를 load 주소로 복사합니다. 부트로더는 복사하는 데이터가 코드인지 데이터인지 해석하지 않으며, run 주소에도 관여하지 않습니다.

### 진입점으로 분기

> After the copy is completed, it transfers control to the program. — SPRUI03B, *Bootstrap Loading*

복사가 끝나면 부트로더는 진입점(entry point)으로 분기하여 애플리케이션에 제어를 넘깁니다.

### 부트로더가 하지 않는 일

부트로더의 일은 load image를 완성하고 진입점으로 분기하는 것까지입니다. 그 이후의 일은 애플리케이션이 맡습니다.

- load 주소와 run 주소가 다른 섹션의 복사
- 스택 설정, 전역 변수 초기화 같은 C 실행 환경 준비

부트로더 루틴은 C 실행 환경이 준비되기 전에 실행되는 코드이므로, C 실행 환경을 준비하는 일은 부트로더가 제어를 넘긴 뒤 애플리케이션의 `_c_int00`이 수행합니다.

## 7. 진입점(entry point): 부트로더와 애플리케이션의 경계

> The entry point is the address at which the execution of the program begins. This is the address of the startup routine. The startup routine is responsible for initializing and calling the rest of the program. — SPRUI03B, *Entry Point*

진입점(entry point)은 프로그램의 실행이 시작되는 주소이며, startup routine의 주소입니다. startup routine은 실행에 필요한 초기화를 수행하고 프로그램의 나머지 부분을 호출합니다. C/C++ 프로그램에서 startup routine은 보통 `_c_int00`입니다. 프로그램이 load된 뒤 진입점 값이 PC 레지스터에 놓이면 CPU가 실행을 시작합니다.

### 링커가 정하는 진입점

object 파일에는 진입점 필드가 있으며, C/C++ 프로그램에서는 링커가 기본으로 `_c_int00`을 채웁니다. SPRUI03B의 링커 장에 따르면, 링커는 진입점으로 사용할 값을 다음 순서로 찾습니다.

| 순서  | 진입점으로 사용하는 값                   |
| --- | ------------------------------ |
| 1   | `--entry_point` 옵션으로 지정한 전역 심볼 |
| 2   | `_c_int00` 심볼 (있는 경우)       |
| 3   | `_main` 심볼 (있는 경우)             |
| 4   | 0 (기본값)                        |

앞의 세 값은 심볼 테이블에 있는 외부 심볼이어야 합니다. 진입점을 직접 바꾸는 방법은 1번 `--entry_point` 옵션이며, 2~4번은 옵션이 없을 때 링커가 차례로 찾는 값입니다. C 컴파일러가 만든 코드를 링크할 때는 `_c_int00`이 진입점이어야 합니다.

### 진입점은 프로그램 안에 기록되어야 함

> The device itself cannot read the entry point field from the object file, so it has to be encoded in the program somewhere. — SPRUI03B, *Entry Point*

**object 파일의 진입점 필드는 디바이스가 읽지 않습니다.** 디바이스가 실행하는 것은 메모리에 놓인 프로그램이며, object 파일 자체가 아닙니다. 따라서 진입점은 프로그램을 시작시키는 주체가 볼 수 있는 곳에 기록되어야 하며, 다음의 3가지 경우가 있습니다.

|프로그램을 시작시키는 주체|진입점이 기록되는 곳|동작|
|---|---|---|
|부트로더|boot table의 entry point 필드|부트로더가 실행을 마치면 진입점으로 분기|
|인터럽트 벡터|RESET 인터럽트 핸들러|RESET이 걸리면 startup routine이 실행됨|
|호스트 디버거(CCS)|디버거가 직접 설정|디버거가 PC를 진입점 값으로 설정|

부트로더를 사용하는 경우, 앞에서 본 boot table 헤더의 분기 주소가 이 entry point 필드입니다. hex converter에서는 `--entrypoint` 옵션으로 boot loading 후 실행을 시작할 주소나 전역 심볼을 지정할 수 있습니다.

### `_c_int00`

> The name `_c_int00` means that it is the interrupt handler for interrupt number 0, RESET, and that it sets up the C environment. — SPRUI03B, `_c_int00`

`_c_int00`이라는 이름은 0번 인터럽트인 RESET의 핸들러이며, C 실행 환경을 설정한다는 뜻입니다. 이름이 반드시 `_c_int00`일 필요는 없지만, 링커는 C 프로그램의 진입점을 기본으로 `_c_int00`으로 설정하며, 컴파일러의 run-time-support(RTS) 라이브러리가 기본 구현을 제공합니다.

SPRUI03B는 `_c_int00`이 수행하는 일을 다음 순서로 설명합니다.

1. 스택 포인터(SP) 설정
2. data page pointer(DP) 설정
3. 설정 레지스터(configuration register) 설정
4. *.cinit* 테이블을 처리해 전역 변수 초기화
5. *.pinit* 테이블을 처리해 C++ 전역 객체 생성
6. 인자와 함께 `main` 호출
7. `main`이 반환되면 `exit` 호출

SP·DP 설정, `.cinit` 처리, `main` 호출 과정과 EABI·COFF ABI의 차이는 [`_c_int00` 글](/docs/embedded/_c_int00---main-호출-이전-c-환경-구축/)에서 다룹니다.

### 부팅의 경계

진입점은 부트로더의 일이 끝나고 애플리케이션의 일이 시작되는 지점입니다. 지금까지의 내용을 정리하면 아래의 표와 같습니다.

|시점|주체|하는 일|
|---|---|---|
|빌드|링커|섹션의 load·run 주소 결정, 진입점 결정|
|빌드|hex converter|boot table 구성, 헤더에 진입점 기록|
|실행|부트로더|하드웨어 설정, Boot → Load 복사, 진입점으로 분기|
|실행|`_c_int00`|C 실행 환경 준비(전역 변수 초기화 포함), `main` 호출|
|실행|사용자 코드|load 주소와 run 주소가 다른 섹션의 복사(필요한 경우), 애플리케이션 동작|

## 8. 예시: TMS320F28335

앞에서 설명한 부트 단계가 실제 디바이스에서 어떻게 나타나는지 TMS320F28335의 boot ROM으로 확인해보겠습니다. 내용은 *TMS320x2833x, 2823x Boot ROM Reference Guide*(SPRU963A)를 기준으로 합니다.

### Reset vector와 boot ROM

> The on-chip boot ROM is factory programmed with boot-load routines and both fixed-point and floating-point math tables. — SPRU963A, *1 Boot ROM Overview*

F28335의 boot ROM은 0x3F E000 ~ 0x3F FFFF에 있으며, 제조 시 부트로딩 루틴과 고정소수점·부동소수점 math table이 기록됩니다. [TI Linker Command File Primer](/docs/embedded/ti-linker-command-file-primer/)에서 *FPUmathTables* 같은 섹션을 `TYPE = NOLOAD`로 배치한 예제가 이 math table을 사용하는 경우입니다.

> The reset vector is factory programmed to point to the InitBoot function stored in the boot ROM. This function starts the boot load process. — SPRU963A, *1.1 Boot ROM Memory Map*

boot ROM의 마지막 영역인 0x3F FFC0 ~ 0x3F FFFF에는 CPU 벡터 테이블이 있고, 첫 항목인 RESET 벡터(0x3F FFC0)는 boot ROM의 `InitBoot` 함수를 가리킵니다. 리셋되면 CPU는 RESET 벡터가 가리키는 `InitBoot`부터 실행하며, `InitBoot`가 부트 과정을 시작합니다. 즉, F28335의 primary bootloader는 boot ROM에 있으며 reset vector를 통해 시작됩니다.

### Boot Mode 선택

`InitBoot`는 `SelectBootMode`를 호출해 부트 방식을 고릅니다. 부트 방식은 GPIO87 ~ GPIO84의 4핀으로 선택하며, 16개의 부트 모드가 정의되어 있습니다. 이 중 Flash로 분기하는 모드와 주변장치로 부팅하는 모드를 살펴보겠습니다.

### Flash로 분기하는 경우

모드 F(*Jump to Flash*)를 선택하면 boot ROM은 아래 순서로 동작합니다.

1. `InitBoot`가 `SelectBootMode`를 호출합니다.
2. `SelectBootMode`가 `ADC_cal`(ADC 보정 함수)을 호출하고, Flash로의 분기를 선택합니다.
3. `ExitBoot`를 거쳐 0x33 FFF6으로 분기합니다.
4. 0x33 FFF6에는 사용자가 기록한 분기 명령이 있으며, 이 명령이 제어를 애플리케이션으로 넘깁니다.

boot ROM은 Flash의 내용을 복사하지 않고, 정해진 주소인 0x33 FFF6으로 분기만 합니다. 앞에서 "primary bootloader가 항상 복사를 수행하는 것은 아니다"라고 한 경우입니다. 프로그램은 Flash에 놓인 그대로 실행되므로 XIP 구성입니다.

이 경우 boot ROM은 애플리케이션의 진입점을 알지 못합니다. boot ROM이 아는 것은 0x33 FFF6이라는 고정된 주소뿐이며, 그 자리에 `_c_int00`으로 가는 분기 명령을 두는 것은 사용자의 몫입니다. TI의 예제 코드에서는 *codestart* 섹션에 이 분기 명령을 두고 이 섹션을 0x33 FFF6에 배치하며, 워치독 비활성화 루틴을 거쳐 `_c_int00`으로 분기합니다(SPRAAU8A). 진입점을 고정 주소로 사용하는 방식입니다.

### 주변장치로 부팅하는 경우

SCI나 SPI 같은 주변장치 부팅 모드를 선택하면, boot ROM의 bootloader가 외부에서 data stream을 받아 메모리에 적재합니다.

> The first 16-bit word in the data stream is known as the key value. The key value is used to tell the bootloader the width of the incoming stream: 8 or 16 bits.
> For an 8-bit data stream, the key value is 0x08AA and for a 16-bit stream it is 0x10AA.
> — SPRU963A, *2.10 Bootloader Data Stream Structure*

data stream의 구조는 16-bit word 단위로 정의됩니다.

|위치 (16-bit word)|내용|
|---|---|
|1|key value (8-bit stream: 0x08AA, 16-bit stream: 0x10AA)|
|2 ~ 9|레지스터 초기화 값 또는 향후 사용을 위한 예약 (8 words)|
|10 ~ 11|entry point (22-bit 주소)|
|12|첫 블록의 크기|
|13 ~ 14|첫 블록의 목적지 주소|
|이후|블록 데이터, 다음 블록의 크기·목적지 주소·데이터 반복|
|마지막|블록 크기 0x0000 (전송 종료)|

bootloader는 key value로 stream의 폭을 확인하고, 블록마다 크기와 목적지 주소를 읽어 데이터를 목적지에 복사합니다. 크기가 0인 블록을 만나면 로딩을 마치고, stream에 기록된 entry point로 분기합니다. 만약 key value가 맞지 않으면 Flash로 분기하게 되어 있습니다. data stream은 C2000 코드 생성 도구의 hex utility(hex2000)로 만들 수 있습니다.

이 구조는 앞에서 본 C6000 boot table과 같은 구성입니다. 진입점이 앞쪽에 기록되어 있고, 크기·목적지 주소·데이터로 이루어진 블록이 반복되며, 크기 0으로 끝납니다. SPRU513N의 hex conversion utility 장도 C28x의 on-chip bootloader가 읽는 이 데이터를 boot table이라고 부릅니다.

즉, primary bootloader도 boot table을 읽을 수 있습니다. 차이는 형식을 정하는 주체입니다. 앞에서 본 C6000 boot table은 사용자가 작성하는 secondary bootloader를 위한 모델 형식이므로, 부트로더와 이미지의 형식이 일치하기만 하면 바꿀 수 있습니다. 반면 F28335의 boot table은 boot ROM에 있는 primary bootloader가 직접 읽으므로, 형식은 boot ROM이 정한 대로 따라야 합니다. 이 경우 secondary bootloader 없이 primary bootloader가 프로그램 전체를 적재합니다.

### 두 경로 비교

| 항목                     | 1. Flash로 분기         | 2. 주변장치로 부팅                 |
| ---------------------- | -------------------- | --------------------------- |
| primary bootloader의 복사 | 없음                   | data stream의 블록을 목적지 주소로 복사 |
| 프로그램이 실행되는 위치          | Flash (XIP)          | 목적지 주소의 메모리 (Copy-to-RAM)   |
| 진입점을 아는 방법             | 고정 주소 0x33 FFF6 (약속) | data stream의 entry point 필드 |
| secondary bootloader   | 없음                   | 없음                          |

같은 primary bootloader가 boot mode에 따라 복사 없이 분기만 하기도 하고, 프로그램을 직접 적재하기도 합니다. 앞에서 설명한 XIP와 Copy-to-RAM, 진입점을 아는 두 가지 방법이 한 디바이스 안에서 모두 나타납니다.

## 9. 마무리

이 글에서는 전원이 인가된 뒤 프로그램이 실행되기까지 필요한 일을 boot·load·run 세 주소와 부트 단계로 나누어 살펴보았습니다.
부트로더는 boot 주소의 raw data를 load 주소로 옮기고 진입점으로 분기하는 데까지를 맡고,
그 이후의 load → run 복사와 C 실행 환경 준비는 `_c_int00`을 포함한 애플리케이션이 맡습니다.
TMS320F28335의 boot ROM에서는 primary bootloader가 Flash로 분기만 하는 방법과 주변장치에서 프로그램을 받아 적재하는 방법 모두 가능함을 확인했습니다.
다음 글에서는 XIP와 Copy-to-RAM을 언제 선택하는지,
load 주소와 run 주소가 다른 섹션을 어떻게 복사하는지를 다루도록 하겠습니다.

긴 글 읽어주셔서 감사합니다.
</br>
</br>
</br>

# 참고

- TMS320C6000 Assembly Language Tools v8.2.x User's Guide (SPRUI03B): [https://downloads.ti.com/docs/esd/SPRUI03B/Content/SPRUI03B_HTML/program-loading-and-running.html]
- TMS320C28x Assembly Language Tools v17.6.0.STS User's Guide (SPRU513N): [https://downloads.ti.com/docs/esd/SPRU513N/Content/SPRU513N_HTML/program-loading-and-running.html]
- TMS320x2833x, 2823x Boot ROM Reference Guide (SPRU963A): [https://www.ti.com/lit/pdf/SPRU963]
- SPRAAU8A (TI Application Report, *codestart* / `wd_disable` 예제): [https://ti.com/document-viewer/lit/html/SPRAAU8A/code-start-and-wd-disable-spraau85615]
- TI Linker Command File Primer
