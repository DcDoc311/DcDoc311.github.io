---
title: XIP와 Copy-to-RAM
date: 2026-11-22
categories:
  - Embedded
tags:
  - bootloader
  - linker
  - TI
---
## 1. 소개

이 글은 [부트로더란](/docs/embedded/부트로더/) 글에 이어, 비휘발성 메모리에 있는 프로그램을 그 자리에서 실행할지(XIP) RAM으로 복사해 실행할지(Copy-to-RAM)를 다룹니다. 이 글은 TI의 *TMS320C6000 Assembly Language Tools v8.2.x User's Guide*(SPRUI03B)의 *Program Loading and Running* 장과 링커 장을 기반으로 작성되었으며, TMS320F28335 예시는 TI 애플리케이션 노트 *Copying Compiler Sections From Flash to RAM on the TMS320F28xxx DSCs*(SPRAAU8A)와 *Running an Application from Internal Flash Memory on the TMS320F28xxx DSP*(SPRA958L)를 함께 참고했습니다. 코드와 설명은 ELF/EABI를 기준으로 합니다.

[부트로더란](/docs/embedded/부트로더/) 글에서는 load 주소와 run 주소가 다른 섹션을 애플리케이션이 명시적으로 복사해야 한다는 데까지 살펴보았습니다. 이 글에서는 실행 위치가 성능을 바꾸는 이유, XIP와 Copy-to-RAM의 구현 방법, 링커가 Load → Run 복사를 돕는 방법, 그리고 XIP와 Copy-to-RAM 둘 중 하나를 고르는 기준을 다룹니다. Flash 쓰기처럼 특정 함수를 반드시 RAM에서 실행해야 하는 경우는 차후 다른 글을 통해 정리할 예정입니다.

## 2. 실행 위치가 성능을 바꾸는 이유

> The downside of using the internal Flash is that wait states are required to access the flash, which leads to slower code execution time. In most applications this is not an issue. Other applications may require zero wait-states for maximum speed. — SPRAAU8A, *Introduction*

Flash는 CPU가 요청한 데이터를 한 클록 안에 돌려주지 못하므로, CPU는 정해진 수의 클록만큼 기다린 뒤 값을 읽습니다. 이 대기 클록을 wait state라고 합니다. 반면 칩 내부 RAM은 wait state 없이(0 wait state) 접근할 수 있습니다. 따라서 같은 코드라도 Flash에서 실행할 때보다 RAM에서 실행할 때 더 빠릅니다.

하지만, RAM은 휘발성 메모리이므로 전원이 꺼지면 내용을 잃습니다. 부팅할 때 필요한 코드와 상수, 초기화 테이블처럼 초기값을 가진 섹션은 RAM에 저장해 둘 수 없고, 반드시 Flash 같은 비휘발성 메모리에 있어야 합니다. 변수나 스택처럼 초기값이 없는 섹션은 옮길 내용이 없으므로 처음부터 RAM에 배치됩니다.

Flash 실행의 손실을 줄이는 하드웨어 기능도 있습니다. C2000 디바이스는 Flash에서 실행할 때 code-prefetch와 data caching을 지원합니다.

> Both code-prefetch and data caching are disabled at power-up. Application software must enable code-prefetch and configure the wait states appropriately. It also needs to enable the data cache. — *C2000 Software Optimization Guide*, *Memory*

Flash에서 실행하는 프로그램은 리셋 직후 가장 느린 상태로 시작하며, wait state 설정과 prefetch·cache 활성화는 애플리케이션이 직접 해야 합니다.

## 3. XIP (eXecute In Place)

XIP(eXecute In Place)는 비휘발성 메모리에 있는 코드를 그 자리에서 실행하는 방식입니다. load 주소와 run 주소가 같으므로 Load → Run 복사가 없고, RAM도 사용하지 않습니다. [부트로더란](/docs/embedded/부트로더/) 글에서 본 TMS320F28335의 Flash 부팅이 XIP 구성입니다. boot ROM은 Flash의 정해진 주소로 분기만 하고, 프로그램은 Flash에 놓인 그대로 실행됩니다.

XIP의 비용은 접근 속도입니다. 모든 명령어와 상수를 Flash에서 읽으므로 wait state만큼 실행이 느려지며, prefetch와 cache로 이 손실을 줄일 수 있습니다. SPRAAU8A는 대부분의 애플리케이션에서는 Flash의 wait state가 문제가 되지 않는다고 합니다. 그만큼 타이밍 크리티컬한 문제가 있는 경우는 흔치 않는것 같습니다.

## 4. Copy-to-RAM

Copy-to-RAM은 비휘발성 메모리에 load된 내용을 RAM으로 복사한 뒤 실행하는 방식입니다. 무엇을 복사하는지에 따라 2가지로 나눌 수 있습니다.

### 4.1 전체 섹션 복사

SPRAAU8A는 초기화된 컴파일러 섹션 전체를 Flash에서 RAM으로 복사하는 방법을 설명합니다.

> The solution presented allows designers to copy initialized compiler sections (.text, .cinit, .econst, .switch, etc.) from the Flash to RAM at runtime to allow maximum execution speed. This gives code execution a boost from up to 15 wait-states to 0 wait-states. — SPRAAU8A, *Introduction*

(위 섹션 이름은 COFF ABI 기준이며, EABI에서는 *.econst* 대신 *.const*를 사용합니다.)

복사는 `copy_sections`라는 어셈블리 코드가 수행하며, 실행 흐름은 다음과 같습니다.

> The general software flow for this functionality is: code_start → wd_disable → copy_sections → c_int00 → main(). This software flow only differs from a standard application software flow by calling the copy_sections routine. — SPRAAU8A, *Description*

`copy_sections`는 `_c_int00`보다 먼저 실행됩니다. *.text*를 RAM으로 옮기면 `_c_int00` 자신도 *.text* 안에 있으므로, `_c_int00`을 호출하기 전에 run 주소로 복사해 두어야 하기 때문입니다. 따라서 `copy_sections`는 C 실행 환경이 준비되기 전에 실행되는 어셈블리 코드이며, 자신은 복사 대상이 아니라 Flash에서 XIP로 실행됩니다. 이 방식으로 Flash에 추가되는 것은 `copy_sections` 루틴뿐입니다.

`copy_sections`는 섹션마다 링커가 정의한 load 시작 주소, run 시작 주소, 크기를 레지스터에 넣고 복사 루틴을 호출합니다. 주소와 크기를 얻는 방법은 5절에서 설명하는 address and dimension 연산자입니다.

```asm
	MOVL XAR5,#_text_size       ; Store Section Size in XAR5
	MOVL ACC,@XAR5              ; Move Section Size to ACC
	MOVL XAR6,#_text_loadstart  ; Store Load Starting Address in XAR6
	MOVL XAR7,#_text_runstart   ; Store Run Address in XAR7
	LCR copy                    ; Branch to Copy

copy:
	B return,EQ                 ; Return if ACC is Zero (No section to copy)
	SUBB ACC,#1
	RPT AL                      ; Copy Section From Load Address to
	|| PWRITE *XAR7, *XAR6++    ; Run Address
return:
	LRETR                       ; Return
```

위 코드는 SPRAAU8A의 `copy_sections` 중 *.text*를 복사하는 부분입니다. `_text_size`, `_text_loadstart`, `_text_runstart`는 링커 명령 파일의 연산자로 정의한 심볼로, 각각 섹션의 크기, load 시작 주소, run 시작 주소입니다. 앞부분은 크기를 ACC에, load 시작 주소를 XAR6에, run 시작 주소를 XAR7에 넣고 `copy` 서브루틴을 호출합니다. `copy`는 크기가 0이면 복사할 섹션이 없는 것으로 보고 바로 돌아갑니다. 그렇지 않으면 `RPT`로 다음 명령인 `PWRITE`를 크기만큼 반복해, load 주소(XAR6)의 데이터를 run 주소(XAR7)로 씁니다. `RPT`는 지정한 값보다 한 번 더 반복하므로, 앞에서 `SUBB ACC,#1`로 크기를 1 줄입니다. `copy_sections`는 *.cinit*, *.const* 등 다른 섹션에도 같은 순서를 반복합니다.

### 4.2 필요한 함수만 복사

모든 섹션을 RAM으로 옮길 필요가 없다면, 실행 속도가 중요한 함수만 RAM으로 옮길 수 있습니다. 문서 SPRA958L은 이 방법을 설명하며, SPRAAU8A도 대부분의 C2000 애플리케이션에는 이 방법을 사용하라고 안내합니다.

```c
#pragma CODE_SECTION(InitFlash, "secureRamFuncs")
```

위 코드는 SPRA958L의 예제로, `CODE_SECTION` pragma를 사용해 `InitFlash` 함수를 *.text*가 아닌 *secureRamFuncs* 섹션에 배치합니다. 이렇게 RAM에서 실행할 함수만 별도의 섹션에 모읍니다.

링커 명령 파일에서는 이렇게 모은 섹션만 load 주소를 Flash에, run 주소를 RAM에 두고, 나머지 섹션은 Flash에서 XIP로 실행합니다. 복사는 `main()` 안에서 `memcpy`로 수행합니다. [TI Linker Command File Primer](/docs/embedded/ti-linker-command-file-primer/)의 *.TI.ramfuncs* 예제가 이 방식입니다.

두 방식의 차이는 아래의 표와 같습니다.

|항목|4.1 전체 섹션 복사 (SPRAAU8A)|4.2 필요한 함수만 복사 (SPRA958L)|
|---|---|---|
|복사 대상|초기화된 컴파일러 섹션 전체|*ramfuncs*에 넣은 함수|
|복사 시점|`_c_int00` 전 (C 실행 환경 이전)|`main()` 안 (C 실행 환경 이후)|
|복사 코드|어셈블리 `copy_sections`|C 코드 `memcpy`|
|링커 명령 파일|섹션마다 load = Flash, run = RAM|*ramfuncs*만 load = Flash, run = RAM|

### 반드시 RAM에서 실행해야 하는 코드

함수를 RAM으로 옮기는 이유가 항상 성능인 건 아닙니다. Flash의 wait state를 설정하는 코드는 Flash에서 실행할 수 없습니다.

> The initialization code for the flash control registers cannot be executed from the flash memory or unpredictable results may occur. Therefore, the initialization function for the flash control registers must be copied from flash (its load address) to RAM (its run address) at runtime. — SPRA958L, *Initializing the Flash Control Registers*

SPRA958L의 예제는 Flash 설정 함수 `InitFlash`를 *secureRamFuncs* 섹션에 넣고, `main()`에서 `memcpy`로 이 섹션을 RAM에 복사한 뒤 `InitFlash`를 호출합니다. 복사가 끝나기 전에 `InitFlash`를 호출하면 RAM의 run 주소에는 아직 코드가 없으므로, **복사는 반드시 `InitFlash` 호출보다 먼저 이루어져야 합니다.**

## 5. 링커가 제공하는 것

[부트로더란](/docs/embedded/부트로더/) 글에서 load 주소와 run 주소가 다른 섹션은 애플리케이션이 명시적으로 복사해야 한다고 했습니다. 이 복사를 하려면 애플리케이션은 3가지 값을 알아야 합니다. load 시작 주소, run 시작 주소, 그리고 크기입니다.

> Symbols in assembly code and object files almost always refer to the run address. When you look at an address in the program, you are almost always looking at the run address. — SPRUI03B, *Load and Run Addresses*

링커는 섹션 안의 모든 심볼을 run 주소로 확정합니다. 따라서 섹션의 라벨을 그대로 참조하면 run 주소만 얻을 수 있고, 복사의 출발지인 load 주소는 별도의 방법으로 얻어야 합니다. SPRUI03B는 이를 위해 2가지 방법을 제공하며, 이 값들을 묶어 링커가 직접 만들어 주는 copy table도 제공합니다.

### `.label` 지시어로 load 주소 참조

> The .label directive defines a special symbol that refers to the section's load address. Thus, whereas normal symbols are relocated with respect to the run address, .label symbols are relocated with respect to the load address. — SPRUI03B, *Referring to the Load Address by Using the .label Directive*

첫 번째 방법은 어셈블러의 `.label` 지시어입니다. 일반 심볼은 run 주소를 기준으로 재배치되지만, `.label`로 정의한 심볼은 load 주소를 기준으로 재배치됩니다. 복사할 코드의 시작과 끝에 `.label` 심볼을 두면 load 시작 주소와 load 끝 주소를 얻을 수 있고, 두 주소의 차이가 크기가 됩니다.

```asm
	.sect ".fir"
	.align 4
	.label fir_src
fir
	; insert code here
	.label fir_end
	.text
	MVKL fir_src, A4
	MVKH fir_src, A4
	MVKL fir_end, A5
	MVKH fir_end, A5
	MVKL fir, A6
	MVKH fir, A6
	SUB A5, A4, A1
loop:
[!A1] B done
	LDW *A4++, B3
	NOP 4
	; branch occurs
	STW B3, *A6++
	SUB A1, 4, A1
	B loop
	NOP 5
	; branch occurs
done:
	B fir
	NOP 5
	; call occurs
```

위 코드는 SPRUI03B의 Example 8-10으로, *.fir* 섹션을 load 주소에서 run 주소로 복사한 뒤 실행합니다. *.fir* 섹션 안에는 3개의 심볼이 있습니다. `fir_src`와 `fir_end`는 `.label`로 정의했으므로 load 주소를 가리키고, 일반 라벨인 `fir`는 run 주소를 가리킵니다. *.text*의 복사 코드는 세 주소를 레지스터에 넣고(A4: load 시작, A5: load 끝, A6: run 시작), `fir_end - fir_src`로 크기(A1)를 구합니다. 이후 크기가 0이 될 때까지 4 bytes씩 load 주소에서 읽어 run 주소에 쓰고, 복사가 끝나면 run 주소인 `fir`로 분기합니다.

`.label`은 어셈블러 지시어이므로, 이 방법은 복사할 코드의 어셈블리 소스 파일 안에서 그 코드의 시작과 끝에 `.label`을 직접 써야 합니다. 따라서 복사 대상이 하나의 어셈블리 소스 파일 안의 하나의 입력 섹션일 때는 잘 동작하지만, 복사할 코드가 여러 소스 파일에 흩어져 있거나 출력 섹션 전체를 복사하려는 경우에는 복잡해집니다. 출력 섹션 안에서 입력 섹션들이 어떤 순서로 배치될지는 링크 시점에 링커가 정하므로, 각 소스 파일은 출력 섹션 전체의 시작과 끝이 어디인지 알 수 없습니다. 이 문제는 시작·끝·크기를 링커 명령 파일에서 링커가 정하도록 하는 두 번째 방법으로 해결합니다.

위의 문제를 제외하더라도 예시처럼 어셈블러를 통한 RAM Copy는 거의 없을것 같습니다. 요즘 누가 굳이 어셈블러를 작성해 쓸까 싶습니다. 


### 주소·크기 연산자

두 번째 방법은 링커 명령 파일의 address and dimension 연산자입니다. 이 연산자는 지정한 할당 단위(allocation unit)의 load 주소, run 주소, 크기로 심볼을 정의합니다. 할당 단위로는 입력 항목, 출력 섹션, GROUP, UNION을 쓸 수 있습니다. 링커가 배치를 마친 뒤 값을 정하므로, 여러 파일에서 모인 출력 섹션이나 GROUP 전체의 시작·끝·크기도 얻을 수 있습니다.

|연산자|같은 연산자|정의되는 심볼의 값|
|---|---|---|
|`LOAD_START(sym)`|`START(sym)`|load 시작 주소|
|`LOAD_END(sym)`|`END(sym)`|load 끝 주소|
|`LOAD_SIZE(sym)`|`SIZE(sym)`|load 크기|
|`RUN_START(sym)`|—|run 시작 주소|
|`RUN_END(sym)`|—|run 끝 주소|
|`RUN_SIZE(sym)`|—|run 크기|

> NOTE: LOAD_START() and START() are equivalent, as are LOAD_END()/END() and LOAD_SIZE()/SIZE(). The LOAD names are recommended for clarity. — SPRUI03B, *Address and Dimension Operators*

여기서 이상한 점이 있습니다. 하나의 섹션은 load 주소에 있던 내용을 그대로 run 주소로 옮기므로 load 크기와 run 크기가 같습니다. 그렇다면 `LOAD_SIZE()`와 `RUN_SIZE()`를 굳이 따로 둘 필요가 없어 보이지만, 여러 섹션을 묶어 하나의 할당 단위로 다루는 UNION에서는 두 크기가 달라지기 때문입니다. UNION은 여러 섹션이 같은 run 영역을 나눠 쓰는 방법입니다.

---
##### UNION 예시
```ruby
UNION: run = RAM, LOAD_START(union_load_addr),
LOAD_SIZE(union_ld_sz), RUN_SIZE(union_run_sz)
{
.text1: load = ROM, SIZE(text1_size) { f1.obj(.text) }
.text2: load = ROM, SIZE(text2_size) { f2.obj(.text) }
}
```

위 코드는 SPRUI03B *UNIONs*의 예제입니다. *.text1*과 *.text2*는 *ROM*에 각각 따로 load되지만, UNION으로 묶여 *RAM*의 같은 run 영역을 사용합니다. 따라서 `union_ld_sz`는 *ROM*에 놓인 두 섹션을 합한 load 공간의 크기이고, `union_run_sz`는 두 섹션이 번갈아 복사될 *RAM* 영역의 크기입니다. 각 섹션을 복사할 때 필요한 크기는 `text1_size`, `text2_size`로 따로 얻습니다.

--- 

[TI Linker Command File Primer](/docs/embedded/ti-linker-command-file-primer/)의 *.TI.ramfuncs* 예제가 주소·크기 연산자를 사용합니다.

```ruby
	.TI.ramfuncs : LOAD = FLASHD,
                RUN = RAML0,
                LOAD_START(_RamfuncsLoadStart),
                LOAD_END(_RamfuncsLoadEnd),
                RUN_START(_RamfuncsRunStart)
```

위 코드는 *.TI.ramfuncs*의 load 주소를 *FLASHD*에, run 주소를 *RAML0*에 두고, 복사에 필요한 load 시작·끝 주소와 run 시작 주소를 심볼로 정의합니다.

```c
extern uint32_t _RamfuncsLoadStart;
extern uint32_t _RamfuncsLoadEnd;
extern uint32_t _RamfuncsRunStart;

void copy_sections(void) {
	uint32_t size = (uint32_t)&_RamfuncsLoadEnd - (uint32_t)&_RamfuncsLoadStart;
	memcpy(&_RamfuncsRunStart, &_RamfuncsLoadStart, size);
}
```

위 코드는 링커가 정의한 심볼로 *.TI.ramfuncs*를 복사합니다. 링커 심볼은 메모리 공간을 차지하는 변수가 아니며, 심볼의 값이 곧 주소입니다. 따라서 C 코드에서는 `&`로 심볼의 주소를 취해 그 값을 사용합니다.

### Copy table

두 방법 모두 애플리케이션이 3가지 값을 직접 모아 복사 코드를 작성해야 합니다. copy table은 이 3가지 값을 링커가 테이블로 만들어 주는 방법입니다.

> Instruct the linker to automatically generate a copy table that contains (at least) the load address, run address, and size of the component that needs to be copied — SPRUI03B, *Generating Copy Tables With the table() Operator*

copy table은 링커 명령 파일에서 출력 섹션, GROUP, UNION에 `table()` 연산자를 붙여 만듭니다. 링커는 복사 대상마다 load 주소, run 주소, 크기를 담은 레코드를 만들고, 같은 테이블에 속한 레코드를 묶어 하나의 copy table을 구성합니다. `table()`의 괄호 안에 쓴 이름은 이 copy table의 주소를 가리키는 심볼이 됩니다.

```ruby
SECTIONS
{
	...
	UNION
	{
		GROUP
		{
			.task1: { task1.obj(.text) }
			.task2: { task2.obj(.text) }
		} load = ROM, table(_task12_copy_table)

		GROUP
		{
			.task3: { task3.obj(.text) }
			.task4: { task4.obj(.text) }
		} load = ROM, table(_task34_copy_table)

	} run = RAM
	...
}
```

위 코드는 SPRUI03B의 Example 8-18 *Produce Address for Linker Generated Copy Table*입니다. *.task1*·*.task2*를 묶은 GROUP과 *.task3*·*.task4*를 묶은 GROUP은 각각 *ROM*에 따로 load되고, UNION으로 묶여 *RAM*의 같은 run 주소를 사용합니다. 링커는 GROUP마다 load 주소, run 주소, 크기를 담은 copy table을 만들고, 그 주소를 `_task12_copy_table`, `_task34_copy_table` 심볼로 제공합니다. 애플리케이션은 이 심볼만 참조하면 되므로 주소와 크기를 직접 관리할 필요가 없습니다.

실제 복사는 run-time-support(RTS) 라이브러리의 `copy_in()` 함수가 수행합니다. copy table의 구조와 `copy_in()`의 프로토타입은 RTS 헤더 파일 `cpy_tbl.h`에, 함수 정의는 RTS 소스 파일 `cpy_tbl.c`에 있습니다.

```c
void copy_in(COPY_TABLE *tp)
{
   unsigned short i;
   for (i = 0; i < tp->num_recs; i++)
   {
      COPY_RECORD crp = tp->recs[i];
      char *load_addr = (char*)crp.load_addr;
      char *run_addr = (char *)crp.run_addr;

      if (crp.size)
      {
         /*------------------------------------------------------------------*/
         /* Copy record has a non-zero size so the data is not compressed.   */
         /* Just copy the data.                                              */
         /*------------------------------------------------------------------*/
         memcpy(run_addr, load_addr, crp.size);
      }
#if defined(__TI_EABI__) || defined(__ARM_EABI__)
      else if (&__TI_Handler_Table_Base != &__TI_Handler_Table_Limit)
      {
         /*------------------------------------------------------------------*/
         /* Copy record has size zero so the data is compressed. The first   */
         /* byte of the load data has the handler index. Use this index with */
         /* the handler table to get the handler for this data. Then call    */
         /* the handler by passing the load and run address.                 */
         /*------------------------------------------------------------------*/
         char handler_idx = *load_addr++;
         handler_fn_t handler = __TI_Handler_Table_Base[handler_idx];
         handler(load_addr, run_addr);
      }
#endif
   }
}
```

위 코드는 TI C6000 CGT v8.3.2 RTS의 `cpy_tbl.c`에 있는 `copy_in()`입니다. `copy_in()`은 copy table의 주소를 인자로 받아, 테이블의 레코드 수(`num_recs`)만큼 레코드를 하나씩 처리합니다. 레코드의 크기가 0이 아니면 데이터가 압축되지 않은 것이므로 `memcpy`로 load 주소에서 run 주소로 그대로 복사합니다. 크기가 0이면 데이터가 압축된 것으로 보고, load 데이터의 첫 byte를 handler 번호로 읽어 handler 테이블에서 압축 해제 함수를 찾은 뒤 load 주소와 run 주소를 넘겨 호출합니다. 압축 레코드 처리는 EABI에서만 컴파일됩니다.

앞의 예제에서 애플리케이션은 *.task1*이나 *.task2*를 실행하기 전에 `copy_in(&_task12_copy_table)`을 호출하고, *.task3*이나 *.task4*가 필요해지면 `copy_in(&_task34_copy_table)`을 호출해 같은 *RAM* 영역을 덮어씁니다.

### BINIT

copy table은 애플리케이션이 원하는 시점에 `copy_in()`을 호출해 사용합니다. 부팅 직후 한 번만 복사하면 되는 섹션이라면, 이 호출마저 링커와 시작 코드에 맡길 수 있습니다.

> The linker supports a special copy table name, BINIT (or binit), that you can use to create a boot-time copy table. — SPRUI03B, *Boot-Time Copy Tables*

`table(BINIT)`을 지정한 섹션은 BINIT이라는 특수한 copy table에 모입니다. 링커는 이 테이블을 `__binit__` 심볼로 접근할 수 있게 하며, BINIT 테이블은 *.cinit* 처리보다 먼저 처리됩니다. 즉, 애플리케이션이 `copy_in()`을 직접 호출하지 않아도 Load → Run 복사가 이루어집니다.

BINIT 테이블을 처리하는 것은 `_c_int00`입니다. TI C6000 CGT v8.3.2 RTS의 `boot.c`를 보면, `_c_int00`은 `_system_pre_init()`이 0이 아닌 값을 반환하면 `AUTO_INIT()`을 호출합니다. `AUTO_INIT()`은 내부에서 `__TI_auto_init_template`을 호출하고, 이 함수가 `run_binit`으로 BINIT 테이블을 처리합니다.

지금까지의 내용을 정리하면, Load → Run 복사를 수행하는 방법은 아래의 3가지입니다.

|방법|복사 코드|주소·크기를 얻는 곳|
|---|---|---|
|직접 복사|애플리케이션 (`memcpy` 등)|`.label` 또는 address and dimension 연산자|
|copy table|애플리케이션이 `copy_in()` 호출|링커가 만든 copy table|
|BINIT|`_c_int00`의 초기화 과정 (`AUTO_INIT()` → `run_binit`)|링커가 만든 BINIT copy table|

### Overlay

앞의 Example 8-18처럼 여러 섹션이 같은 run 영역을 필요에 따라 바꿔 쓰는 구성을 overlay라고 합니다. 링커 명령 파일에서 UNION 선언을 통해 각 구성원들이 같은 run 주소를 갖게 하고, load 주소를 다르게 합니다. run 영역에는 한 번에 하나의 구성만 가능하므로, 애플리케이션은 필요한 구성원을 사용하기 전 해당 구성 코드를 run 영역으로 복사해야 합니다.

> Consider an application that contains a memory overlay that must be managed at run time. — SPRUI03B, *Overlay Management Example*

**부팅 직후의 run 영역**

overlay의 run 영역은 부팅 직후 비어 있습니다. 하나의 구성원에 `table()`을 여러 번 적용하면, 같은 구성원을 BINIT으로 부팅 시 복사해 두고 이후에는 별도의 copy table로 다시 불러올 수 있습니다.

```ruby
SECTIONS
{
	UNION
	{
		.first: { a1.obj(.text), b1.obj(.text), c1.obj(.text) }
			load = EMEM, run = PMEM, table(BINIT), table(_first_ctbl)
		.second: { a2.obj(.text), b2.obj(.text) }
			load = EMEM, run = PMEM, table(_second_ctbl)
	}
	.extra: load = EMEM, run = PMEM, table(BINIT)
	...
}
```

위 코드는 SPRUI03B *Using the table() Operator to Manage Object Components*의 예제입니다. *.first*와 *.second*는 UNION으로 묶여 *PMEM*의 같은 run 영역을 사용합니다. *.first*에는 `table(BINIT)`과 `table(_first_ctbl)`이 함께 적용되어 있으므로, *.first*는 BINIT 테이블과 `_first_ctbl` 두 copy table에 모두 레코드를 갖습니다. 따라서 부팅 시 `_c_int00`이 BINIT 테이블을 처리하면서 *.first*를 run 영역에 미리 복사해 두고, `main`이 시작된 뒤에는 애플리케이션이 `copy_in(&_second_ctbl)`로 *.second*를, `copy_in(&_first_ctbl)`로 다시 *.first*를 run 영역에 불러올 수 있습니다. UNION 밖에 있는 *.extra*는 overlay 구성원이 아니며, *PMEM*의 별도 영역에 BINIT으로 부팅 시 한 번만 복사됩니다.

**load 공간이 나뉘는 경우**

overlay 구성원은 load 공간에서 여러 메모리 범위에 나뉘어 놓일 수 있습니다. 링커의 분할 연산자 `>>`를 load 배치에 쓰면 구성원이 여러 메모리 범위에 조각으로 나뉘어 놓이고, 링커는 조각마다 copy table 레코드를 하나씩 만듭니다. `copy_in()`은 레코드를 차례로 처리하므로, 애플리케이션은 조각의 수와 관계없이 copy table 하나로 구성원 전체를 run 영역에 복사할 수 있습니다.

```ruby
SECTIONS
{
	UNION
	{
		.task1to3: { *(.task1), *(.task2), *(.task3) }
			load >> LMEM1 | LMEM2 | LMEM4, table(_task13_ctbl)
		GROUP
		{
			.task4: { *(.task4) }
			.task5: { *(.task5) }
			.task6: { *(.task6) }
			.task7: { *(.task7) }
		} load >> LMEM1 | LMEM3 | LMEM4, table(_task47_ctbl)
	} run = PMEM
	...
	.ovly: > LMEM4
}
```

위 코드는 SPRUI03B *Splitting Object Components and Overlay Management*의 예제입니다. task 1 ~ 3을 담은 *.task1to3*과 task 4~7을 담은 GROUP이 UNION으로 묶여 *PMEM*의 같은 run 영역을 사용합니다. *.task1to3*은 load 공간에서 *LMEM1*, *LMEM2*, *LMEM4*에 나뉘어 놓일 수 있고, 링커는 나뉜 조각마다 `_task13_ctbl`에 레코드를 하나씩 만듭니다. GROUP에 분할을 적용하면 링커는 GROUP의 각 구성원(*.task4* ~ *.task7*)에 차례로 분할을 적용하며, `_task47_ctbl`에는 모든 구성원의 모든 조각에 대한 레코드가 들어갑니다. 마지막 줄의 *.ovly*는 copy table 자체를 배치하는 지정입니다. 링커는 copy table을 만들 때마다 테이블 하나에 입력 섹션 하나를 만들고, 그 이름을 *.ovly:* 뒤에 테이블 이름을 붙여 정합니다(예: `.ovly:_task13_ctbl`). 즉, *.ovly*는 사용자가 임의로 짓는 이름이 아니라 링커가 copy table 섹션에 붙이는 고정된 이름이며, `.ovly: > LMEM4`는 이 입력 섹션들을 모아 *LMEM4*에 배치합니다. BINIT 테이블은 같은 방식으로 *.binit* 섹션에 만들어집니다.

**run 배치는 나눌 수 없음**

load 배치와 달리 UNION이나 UNION 구성원의 run 배치에는 분할 연산자를 쓸 수 없습니다. 링커는 이를 위반한 지정을 발견하면 경고를 출력하고 해당 분할 연산자를 무시합니다. 위 예제에서도 *.task1to3*의 내용은 load 공간에서는 여러 조각으로 나뉘지만, run 공간인 *PMEM*에서는 하나의 연속된 영역에 놓입니다. UNION의 구성원들은 모두 같은 run 시작 주소를 공유하고, 각 구성원 안의 코드는 그 run 주소를 기준으로 링크되므로 run 영역은 하나의 연속된 블록이어야 합니다. 조각으로 나뉘어 있어도 되는 것은 복사 전의 load 데이터뿐이며, 복사가 끝난 run 영역의 모습은 분할하지 않은 섹션과 같습니다.

```c
#include <cpy_tbl.h>
extern far COPY_TABLE _task13_ctbl;
extern far COPY_TABLE _task47_ctbl;
extern void task1(void);
...
extern void task7(void);
main()
{
	...
	copy_in(&_task13_ctbl);
	task1();
	task2();
	task3();
	...
	copy_in(&_task47_ctbl);
	task4();
	task5();
	task6();
	task7();
	...
}
```

위 코드는 SPRUI03B의 Example 8-22 *Split Object Component Driver*를 EABI 기준으로 옮긴 것입니다. 원 예제는 COFF ABI 기준이라 C 코드에서 `task13_ctbl`처럼 앞의 `_`를 뺀 이름을 쓰지만, EABI에서는 C 식별자가 그대로 심볼 이름이 되므로 링커 명령 파일의 `_task13_ctbl`과 같은 이름으로 선언합니다. 애플리케이션은 task 1 ~ 3을 호출하기 전에 `copy_in(&_task13_ctbl)`로 *.task1to3*의 모든 조각을 *PMEM*에 복사하고, task 4 ~ 7이 필요해지면 `copy_in(&_task47_ctbl)`로 같은 *PMEM* 영역을 task 4 ~ 7로 덮어씁니다. 덮어쓴 뒤에는 task 1~3이 run 영역에 없으므로, 다시 호출하려면 `copy_in(&_task13_ctbl)`을 먼저 호출해야 합니다. `copy_in()`이 조각 수만큼 레코드를 처리하므로, 애플리케이션은 load 공간이 몇 조각으로 나뉘었는지 알 필요가 없습니다.

### Run-time relocation

> At times you may want to load code into one area of memory and move it to another area before running it. — SPRUI03B, *Run-Time Relocation*

지금까지 살펴본 직접 복사, copy table, BINIT, overlay는 모두 프로그램이 실행을 시작한 뒤 프로그램 자신의 코드가 수행하는 복사입니다. BINIT도 애플리케이션에 포함된 `_c_int00`의 초기화 과정에서 일어나므로 마찬가지입니다. 이처럼 실행 중에 섹션을 load 주소에서 run 주소로 옮기는 것을 run-time relocation이라고 합니다.

[부트로더란](/docs/embedded/부트로더/) 글의 3가지 방향으로 다시 정리하면, 부트로더가 프로그램 실행 전에 수행하는 복사는 Boot → Load이고, 프로그램이 실행을 시작한 뒤 수행하는 run-time relocation은 Load → Run입니다. 복사 시점은 부팅 직후 한 번일 수도 있고(*.TI.ramfuncs*, BINIT), 실행 중 필요할 때마다일 수도 있습니다(overlay).

## 6. 상황별 Boot / Load / Run

지금까지의 내용을 TMS320F28335의 Flash 부팅을 기준으로 [부트로더란](/docs/embedded/부트로더/) 글의 3가지 주소에 대입하면 아래의 표와 같습니다.

|상황|Boot|Load|Run|Boot → Load|Load → Run|
|---|---|---|---|---|---|
|XIP 코드|Flash|Flash|Flash|없음|없음|
|상수 (*.const*)|Flash|Flash|Flash|없음|없음|
|함수 단위 복사 (*ramfuncs*)|Flash|Flash|RAM|없음|`main()`의 `memcpy`|
|전체 섹션 복사 (*.text*)|Flash|Flash|RAM|없음|`copy_sections` (`_c_int00` 전)|
|`table(BINIT)` 섹션|Flash|Flash|RAM|없음|`_c_int00` (*.cinit* 처리 전)|
|overlay 구성원|Flash|Flash|RAM (공유)|없음|`copy_in()` (필요할 때마다)|
|boot ROM math table (`TYPE = NOLOAD`)|—|—|boot ROM|없음|없음|
|주변장치(SCI) 부팅으로 받은 코드|외부 장치|RAM|RAM|boot ROM bootloader|없음|

**Flash 부팅에서는 Boot 주소와 Load 주소가 같습니다.**

F28335의 boot ROM은 Flash 부팅 모드에서 복사하지 않고 분기만 하므로, Flash에 기록된 위치가 곧 load 주소입니다. Boot → Load에 해당하는 일은 부팅 시점이 아니라, Flash programmer가 load image를 Flash에 기록하는 시점에 이미 끝납니다. [부트로더란](/docs/embedded/부트로더/) 글에서 본 로딩 방법 중 EPROM 기록에 해당합니다.

**Load → Run 복사는 모두 애플리케이션이 합니다.**

복사하는 코드가 `copy_sections`이든 `_c_int00`이든 `main()`의 `memcpy`이든, 모두 링크된 프로그램의 일부이며 boot ROM이 분기한 뒤에 실행됩니다. 차이는 C 실행 환경을 기준으로 한 복사 시점입니다.

`TYPE = NOLOAD`로 배치한 math table은 이미 boot ROM에 있는 데이터를 참조만 합니다. 링커는 이 섹션의 주소만 정하고 load할 데이터를 만들지 않으므로, Boot 주소와 Load 주소가 의미를 갖지 않습니다. 

주변장치 부팅에서는 boot ROM의 bootloader가 외부 장치에서 받은 data stream을 목적지 주소에 적재하므로, 1편에서 본 Boot → Load 복사가 부팅 시점에 실제로 일어납니다.

## 7. 선택 기준

XIP와 Copy-to-RAM은 둘 중 하나만 고르는 문제가 아니라, 섹션마다 실행 위치를 정하는 문제입니다. 기준은 실행 속도, RAM 용량, 부팅 지연 3가지이며, 여기에 반드시 RAM에서 실행해야 하는 코드가 더해집니다.

|방식|실행 속도|RAM 사용|`main()` 진입 전 지연|
|---|---|---|---|
|XIP|Flash wait state (prefetch·cache로 완화)|없음|없음|
|함수 단위 복사|복사한 함수만 0 wait state|복사한 함수 크기만큼|없음 (`main()` 안에서 복사)|
|전체 섹션 복사|전체 0 wait state|초기화된 섹션 전체|전체 섹션 복사 시간|

**RAM 용량:** 전체 섹션 복사는 내부 RAM 크기에 따라 제한됩니다.

> The limiting factor for this implementation is the amount of internal RAM available on the TMS320F28xxx DSCs. This limits what projects can implement this functionality. If the project is too large to fit in the RAM, this functionality cannot be implemented. — SPRAAU8A, *Limitations*

**부팅 지연:** 전체 섹션 복사는 `main()`에 진입하기 전에 모든 섹션을 복사하므로 그만큼 시작이 늦어집니다. 모든 섹션을 옮길 필요가 없거나 RAM이 부족한 경우에 대해 SPRAAU8A는 다음과 같이 설명합니다.

> In applications requiring this functionality, not all initialized compiler sections may need to be copied to RAM or have enough RAM to copy all the sections. The application code itself may only need to be copied. — SPRAAU8A, *Suggestions*

이 경우 *.text*만 RAM으로 복사하고 나머지 섹션은 Flash에서 load·run하도록 바꾸면, Flash 공간을 아끼고 `main()` 진입 전 시간도 줄일 수 있습니다. 복사 지연 자체를 감당할 수 없다면 SPRA958L의 방법으로 필요한 함수만 복사합니다.

정리하면, 기본은 XIP이고 prefetch·cache를 켜서 Flash 실행의 손실을 줄입니다. 시간 제약이 있는 함수와 Flash를 설정하는 함수처럼 RAM에서 실행해야 하는 함수만 RAM으로 옮깁니다. 일부 함수가 아니라 프로그램 전체를 0 wait state로 실행해야 하고, 초기화된 섹션 전체가 내부 RAM에 들어갈 때 전체 섹션 복사를 선택합니다.

## 8. 예시: TMS320F28335

F28335에서 Flash 부팅 이후의 흐름을 두 방식으로 비교해보겠습니다. 두 흐름 모두 boot ROM이 Flash의 0x33 FFF6으로 분기하는 데서 시작합니다. 0x33 FFF6에는 *codestart* 섹션의 분기 명령이 있으며, SPRA958L은 이 분기를 워치독 비활성화 코드로 먼저 보내도록 수정하는 방법도 같이 설명해줍니다.

### 함수 단위 복사 (SPRA958L)

1. boot ROM → 0x33 FFF6 (*codestart*)
2. 워치독 비활성화 → `_c_int00`
3. `_c_int00`: C 실행 환경 준비, `main()` 호출
4. `main()`: `memcpy`로 *secureRamFuncs* 등 RAM에서 실행할 함수의 섹션 복사
5. `InitFlash` (RAM에서 실행): wait state 등 Flash 설정
6. 이후 애플리케이션 동작 (Flash XIP + RAM 함수)

### 전체 섹션 복사 (SPRAAU8A)

1. boot ROM → 0x33 FFF6 (`code_start`)
2. `wd_disable`
3. `copy_sections` (Flash에서 실행): 초기화된 섹션 전체를 RAM으로 복사
4. `_c_int00` (RAM에서 실행): C 실행 환경 준비, `main()` 호출
5. 이후 애플리케이션 동작 (RAM)

```ruby
MEMORY
{
PAGE 0 :    /* Program Memory */
   BEGIN      : origin = 0x33FFF6, length = 0x000002   /* Flash boot 분기 위치 */
   FLASHA     : origin = 0x338000, length = 0x007F80   /* Flash sector A */
   RAML0L3    : origin = 0x008000, length = 0x004000   /* SARAM L0 ~ L3 */
PAGE 1 :    /* Data Memory */
   RAML4L7    : origin = 0x00C000, length = 0x004000   /* SARAM L4 ~ L7 */
}

SECTIONS
{
   codestart    : > BEGIN,   PAGE = 0     /* boot ROM이 분기하는 첫 명령 */
   wddisable    : > FLASHA,  PAGE = 0     /* Flash에서 XIP 실행 */
   copysections : > FLASHA,  PAGE = 0     /* Flash에서 XIP 실행 */

   .text   : LOAD = FLASHA,  PAGE = 0
             RUN  = RAML0L3, PAGE = 0
             LOAD_START(_text_loadstart),
             RUN_START(_text_runstart),
             SIZE(_text_size)

   .cinit  : LOAD = FLASHA,  PAGE = 0
             RUN  = RAML0L3, PAGE = 0
             LOAD_START(_cinit_loadstart),
             RUN_START(_cinit_runstart),
             SIZE(_cinit_size)

   .const  : LOAD = FLASHA,  PAGE = 0
             RUN  = RAML4L7, PAGE = 1
             LOAD_START(_const_loadstart),
             RUN_START(_const_runstart),
             SIZE(_const_size)

   .bss    : > RAML4L7, PAGE = 1
   .data   : > RAML4L7, PAGE = 1
   .stack  : > RAML4L7, PAGE = 1
}
```

위 코드는 SPRAAU8A의 구성을 바탕으로 EABI 기준으로 직접 작성한 예시 링커 명령 파일입니다. *codestart*는 boot ROM이 분기하는 0x33 FFF6에 놓이고, 워치독 비활성화 코드와 복사 코드는 복사 대상이 아니므로 Flash에 load = run으로 배치합니다. *.text*, *.cinit*, *.const*처럼 초기값을 가진 섹션은 load 주소를 Flash에, run 주소를 RAM에 두고, `copy_sections`가 사용할 load 시작 주소, run 시작 주소, 크기를 연산자로 정의합니다. *.bss*, *.data*, *.stack*처럼 실행 중에 값이 정해지는 섹션은 처음부터 RAM에 배치합니다. 실제 프로젝트에서는 디바이스 데이터시트의 메모리 맵과 TI 예제의 링커 명령 파일을 기준으로 메모리 범위를 정해야 합니다.

두 흐름의 차이는 Load → Run 복사가 `_c_int00`의 앞에 있는지 뒤에 있는지입니다. 전체 섹션 복사는 `_c_int00` 자신을 옮겨야 하므로 C 실행 환경 이전에 어셈블리로 복사하고, 함수 단위 복사는 C 실행 환경이 준비된 뒤 C 코드로 복사합니다. 5절의 BINIT은 그 사이, 즉 `_c_int00` 안에서 *.cinit* 처리 전에 복사합니다.

## 9. 마무리

이 글에서는 프로그램을 Flash에서 그대로 실행하는 XIP와 RAM으로 복사해 실행하는 Copy-to-RAM을 실행 속도, RAM 용량, 부팅 지연의 기준으로 비교했습니다. Load → Run 복사는 애플리케이션이 직접 하거나(`memcpy`, `copy_in()`), `_c_int00`이 BINIT으로 하거나, `_c_int00` 이전의 어셈블리 코드가 할 수 있으며, 링커는 load·run 주소와 크기를 심볼과 copy table로 제공해 이 복사를 돕습니다. 다음 글에서는 부트로더가 읽는 부트 이미지의 형식을 다루도록 하겠습니다.

읽어주셔서 감사합니다.

# 참고

- [TMS320C6000 Assembly Language Tools v8.2.x User's Guide (SPRUI03B)](https://downloads.ti.com/docs/esd/SPRUI03B/Content/SPRUI03B_HTML/program-loading-and-running.html)
- [Copying Compiler Sections From Flash to RAM on the TMS320F28xxx DSCs (SPRAAU8A)](https://www.ti.com/lit/pdf/spraau8)
- [Running an Application from Internal Flash Memory on the TMS320F28xxx DSP (SPRA958L)](https://www.ti.com/lit/pdf/spra958)
- [C2000 Software Optimization Guide, Memory](https://software-dl.ti.com/C2000/docs/optimization_guide/phase3/memory.html)
- [TI Linker Command File Primer](/docs/embedded/ti-linker-command-file-primer/)
- [부트로더란](/docs/embedded/부트로더/)