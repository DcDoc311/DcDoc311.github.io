---
title: Free Range VHDL Ch.7~9
date: 2026-12-07
categories:
  - FPGA
tags:
  - FSM
  - structural
  - component
  - generic
  - RTL
  - register
---
## 서문

지난 포스팅(Ch.4~6)에서는 병행 문장과 process로 조합 회로를 만들고, 플립플롭으로 값을 저장하는 방법을 배웠습니다.

이번 포스팅에서는 이 부품들을 엮어 **동작하는 시스템**을 만드는 방법을 다룹니다. Ch.7에서는 상태를 기억하면서 동작하는 **유한 상태 머신(FSM, Finite State Machine)**, Ch.8에서는 모듈을 블록처럼 조립하는 **구조적 모델링(structural modeling)**, Ch.9에서는 레지스터 사이로 데이터를 옮기는 관점인 **RTL(Register Transfer Level)** 을 이야기합니다.

이 글은 *Free Range VHDL* 교재 챕터 7~9를 기반으로 정리했습니다.

---

## 1. FSM 설계 (Chapter 7)

### 1.1 Moore FSM의 세 블록

교재는 Moore형 FSM을 세 개의 블록으로 나눠 설명합니다(Fig. 7.1).

```
                +------------+    NS    +-----------+    PS    +------------+
 inputs ------->| Next State |--------->|   State   |----+---->|   Output   |-----> outputs
           +--->|  Decoder   |          | Registers |    |     |  Decoder   |
           |    +------------+   CLK -->|>   (FF)   |    |     +------------+
           |                            +-----------+    |
           +---------------------------------------------+
                         PS (present state) feedback
```

| 블록 | 하는 일 | 종류 |
|---|---|---|
| **Next State Decoder** | 외부 입력과 현재 상태(PS)를 보고 다음 상태(NS)를 결정. 플립플롭에 들어갈 여기 방정식(excitation equation)이 이 블록에 있음 | 조합 논리 |
| **State Registers** | 현재 상태를 저장. 클럭 에지가 오면 NS가 새로운 PS가 됨 | 플립플롭 |
| **Output Decoder** | 현재 상태를 디코딩해서 외부 출력을 만듦 | 조합 논리 |

출력이 **현재 상태에만** 의존하기 때문에 Moore형이라고 부릅니다. 즉 Moore형의 출력은 현재 상태에만 영향 받습니다. 세 블록 중 값을 기억하는 것은 State Registers 하나뿐이고, 나머지 둘은 입력이 바뀌면 바로 다시 계산되는 조합 논리입니다.

FSM에는 출력을 만드는 방식이 하나 더 있습니다. 출력이 현재 상태뿐 아니라 **외부 입력에도** 의존하면 **Mealy형**이라고 부릅니다. 위 그림으로 보면 외부 입력이 Next State Decoder뿐 아니라 Output Decoder에도 들어가는 형태입니다. 이 글은 Moore형을 기준으로 설명하고, Mealy형 출력은 1.8절에서 코드와 파형으로 비교합니다.

### 1.2 FSM을 두 개의 process로 나누는 이유

교재는 FSM을 두 개의 process로 작성합니다(Fig. 7.2).

```
 +--------------- comb_proc (Combinatorial Process) ---------------+
 |   Next State Decoder  +  Output Decoder         (no memory)     |
 +-----------------------------------------------------------------+
         ^ PS                                        | NS
         |                                           v
 +--------------- sync_proc (Synchronous Process) -----------------+
 |   State Registers (FF)        <- CLK, CLR                       |
 +-----------------------------------------------------------------+
```

- **Synchronous Process (`sync_proc`)**: 클럭과 리셋을 다루는 State Registers
- **Combinatorial Process (`comb_proc`)**: Next State Decoder와 Output Decoder

교재는 왜 나누는지 길게 설명하지 않지만, 이유는 **두 부분이 지켜야 하는 코딩 규칙이 다르기 때문**입니다.

| | 클럭 process (FF) | 조합 process |
|---|---|---|
| sensitivity list | `CLK`(+ 비동기 리셋)만 | 읽는 신호 **전부** |
| 핵심 규칙 | `rising_edge(CLK)` 안에서만 대입 | **모든 분기에서 모든 출력을 대입** (안 하면 latch) |
| 만들어지는 것 | 플립플롭 | 게이트, MUX |

하나의 process에 섞으면 두 규칙을 동시에 지켜야 해서 실수하기 쉽습니다. 나눠 두면 회로도(Fig. 7.1)의 블록과 코드가 1:1로 대응해서 읽기도 쉬워집니다.

> 실무에서는 FSM 전체를 클럭 process 하나에 쓰는 **1-process 스타일**도 많이 씁니다. 이 경우 출력도 플립플롭에서 나오므로 글리치가 없고 타이밍이 깔끔하지만, 출력이 **한 클럭 늦게** 나옵니다. 어느 쪽이 정답이라기보다 선택의 문제입니다.

### 1.3 FSM 입력의 두 종류: Parallel Inputs vs State Transition Inputs

교재(Fig. 7.2)는 **FSM 바깥에서 FSM으로 들어오는 입력**을, FSM 안에서 어디로 들어가는지에 따라 두 종류로 나눕니다.

| 입력                          | 의미                                                        | Example 18 |
| --------------------------- | --------------------------------------------------------- | ---------- |
| **Parallel Inputs**         | 저장 소자(FF)에 **직접** 작용하는 입력. reset, clear, preset, enable 등 | `CLR`      |
| **State Transition Inputs** | 상태 전이를 결정하는 외부 입력. Next State Decoder로 들어감 (Mealy형이면 Output Decoder에도 들어감, 1.8절) | `TOG_EN`   |

"상태 전이 입력도 결국 FF 값을 바꾸는데 왜 따로 구분하나?" 싶을 수 있습니다. 차이는 **FF에 도달하는 경로**입니다.

```
                                          +-------+
 TOG_EN --->[ Next State Decoder ]--NS--->| D     |
                                          |  FF   |---> PS
 CLK ------------------------------------>|>      |
 CLR ------------------------------------>| CLR   |
                                          +-------+
```

- `TOG_EN`은 다음 상태 논리를 거쳐 FF의 D 입력으로 들어가고, **다음 클럭 에지**에야 반영됩니다.
- `CLR`은 다음 상태 논리를 건너뛰고 FF의 제어 핀으로 바로 들어갑니다. 비동기라면 클럭과 상관없이 즉시 반영됩니다.

그래서 코드에서도 `CLR`은 `sync_proc`에, `TOG_EN`은 `comb_proc`에 들어갑니다.

### 1.4 Listing 7.1 해부: PS와 NS

```vhdl
architecture fsm1 of my_fsm1 is
    type state_type is (ST0, ST1);        -- 열거형 타입 선언
    signal PS, NS : state_type;           -- 현재 상태, 다음 상태
begin
    sync_proc: process(CLK, NS, CLR)      -- State Registers
    begin
        -- take care of the asynchronous input
        if (CLR = '1') then
            PS <= ST0;
        elsif (rising_edge(CLK)) then
            PS <= NS;
        end if;
    end process sync_proc;

    comb_proc: process(PS, TOG_EN)        -- Next State Decoder + Output Decoder
    begin
        Z1 <= '0';                        -- pre-assign output
        case PS is
            when ST0 =>
                Z1 <= '0';                -- Moore output
                if (TOG_EN = '1') then NS <= ST1;
                else                   NS <= ST0;
                end if;
            when ST1 =>
                Z1 <= '1';                -- Moore output
                if (TOG_EN = '1') then NS <= ST0;
                else                   NS <= ST1;
                end if;
            when others =>                -- the catch-all condition
                Z1 <= '0';
                NS <= ST0;
        end case;
    end process comb_proc;
end fsm1;
```

- `type state_type is (ST0, ST1);` 사용자가 만든 **열거형(enumeration) 타입**입니다. C의 `enum`처럼 이름으로 상태를 다루고, 실제 비트 값은 합성기가 정합니다(1.9절).
- `signal PS, NS : state_type;` 현재 상태(Present State)와 다음 상태(Next State)입니다.
- **플립플롭이 생기는 신호는 PS 하나뿐입니다.** PS는 클럭 에지(또는 CLR)에서만 대입되고 그 밖에는 값을 유지해야 하므로 FF가 됩니다. NS는 `comb_proc`의 **모든 분기에서** 대입되므로 기억할 필요가 없는 조합 논리입니다.

### 1.5 두 process의 lock-step 동작

교재는 두 process가 **lock-step**으로 맞물려 돈다고 표현합니다. `comb_proc`가 만든 NS는 다음 클럭 에지에 `sync_proc`에서 PS가 되고, 바뀐 PS는 다시 `comb_proc`를 깨워 NS와 출력을 새로 계산합니다.

```
 time                      TOG_EN  NS    PS    Z1
 after edge 1                0     ST0   ST0   0
 TOG_EN -> 1 (between)       1     ST1   ST0   0    <- NS changes at once (comb_proc)
 edge 2                      1     ST0   ST1   1    <- PS <= NS, then Z1 and NS recomputed
 edge 3                      1     ST1   ST0   0
 TOG_EN -> 0 (between)       0     ST0   ST0   0
 edge 4                      0     ST0   ST0   0    <- stays in ST0
```

핵심은 **NS는 입력이 바뀌는 즉시**, **PS는 클럭 에지에서만** 바뀐다는 점입니다. Moore 출력 Z1은 PS를 따라가므로 클럭 에지 직후에 바뀝니다.

### 1.6 pre-assign과 when others

**`Z1 <= '0';` (pre-assign)**

process 맨 앞에서 출력에 기본값을 먼저 넣어 두는 패턴입니다. 어떤 분기에서 Z1 대입을 빠뜨려도 기본값이 들어가므로 **latch가 생기지 않습니다**(지난 포스팅 2.5절의 기본값 패턴). 출력이 여러 개인 FSM에서는 "1이 되는 경우만" 쓰면 되니 코드도 짧아집니다.

```vhdl
-- pre-assign이 없고, ST1에서 Z2 대입을 빠뜨린 경우 → Z2에 latch
case PS is
    when ST0 => Z2 <= '1'; NS <= ST1;
    when ST1 =>            NS <= ST0;   -- Z2? 이전 값 유지 → latch
    ...

-- pre-assign이 있으면 → 빠뜨려도 '0'
Z2 <= '0';
case PS is
    when ST0 => Z2 <= '1'; NS <= ST1;
    when ST1 =>            NS <= ST0;   -- Z2 = '0'
    ...
```

**`when others`**

`state_type`의 값은 ST0, ST1 두 개뿐이라 이 예제에서는 이미 모든 경우를 덮었고, 문법상으로는 없어도 됩니다. 하지만, 교재에서는 "완전성을 위한 좋은 코딩 관행"이라고 설명합니다. 실제 의미는 **정의되지 않은 상태에 빠졌을 때 알려진 상태로 돌아오게 하는 것**입니다(1.9절).

### 1.7 코드 리뷰: sync_proc의 sensitivity list

Listing 7.1의 `sync_proc`는 `process(CLK, NS, CLR)`입니다. **NS는 필요 없습니다.**

- PS는 `CLR = '1'`이거나 `rising_edge(CLK)`일 때만 바뀝니다. NS가 바뀌어 process가 깨어나도 두 조건 모두 거짓이라 아무 일도 일어나지 않습니다.
- 반면 `CLR`은 **비동기 리셋**이라 반드시 있어야 합니다. 빠지면 시뮬레이션에서 CLR이 클럭 에지 때만 반영되는 것처럼 보입니다.

교재 코드라도 그대로 믿지 말고 한 번 따져 보는 습관이 좋습니다. 이 글의 종합 예제는 `process(CLK, RESET)`으로 씁니다.

### 1.8 Moore 출력 vs Mealy 출력

두 출력 모두 `comb_proc` 안에서 대입되지만 **위치가 다릅니다.** Listing 7.4(Example 20)의 ST0 부분입니다.

```vhdl
when ST0 =>
    Z1 <= '1';                                  -- Moore: when 안, if 밖
    if (X = '0') then NS <= ST1; Z2 <= '0';     -- Mealy: if 안 (입력 X에 따라 달라짐)
    else              NS <= ST0; Z2 <= '1';
    end if;
```

- **Moore 출력(Z1)**: `when` 바로 아래, `if` 밖. 현재 상태만 보고 정해집니다.
- **Mealy 출력(Z2)**: `if` 안. 현재 상태와 **입력**을 같이 보고 정해집니다.

파형에서는 차이가 확실히 보입니다.

```
CLK    __‾‾__‾‾__‾‾__‾‾__‾‾
X      _______‾‾‾‾‾‾‾‾_____
Moore  __________‾‾‾‾‾‾‾‾__    <- 클럭 에지에서만 바뀜 (X를 본 다음 에지에 상태가 바뀐 뒤)
Mealy  _______‾‾‾‾‾‾‾‾_____    <- X가 바뀌는 즉시 바뀜
```

| | Moore | Mealy |
|---|---|---|
| 출력이 의존하는 것 | 현재 상태 | 현재 상태 + 입력 |
| 바뀌는 시점 | 클럭 에지 직후 | 입력이 바뀌는 즉시 |
| 장점 | 출력이 안정적 | 한 클럭 빨리 반응 |
| 주의 | 반응이 한 클럭 늦음 | 입력의 글리치가 출력으로 그대로 전달, 입력→출력 조합 경로가 생김 |

### 1.9 상태 인코딩: binary vs one-hot

**열거형의 실제 비트 표현은 합성기가 정합니다.** Listing 7.2는 `with PS select`로 상태를 출력 Y에 내보내지만, 이건 상태가 '0'/'1'로 표현된 것처럼 **보이게 만든 별도의 디코딩 출력**일 뿐입니다. 실제 상태 레지스터의 비트는 합성기가 고른 인코딩에 따라 다를 수 있습니다.

| | binary (full) | one-hot |
|---|---|---|
| 필요한 FF 수 | ⌈log₂(상태 수)⌉ | 상태 수 |
| 상태 16개 | **4개** | **16개** |
| 4상태 예 (ST0~ST3) | 00, 01, 10, 11 | 1000, 0100, 0010, 0001 |

FF를 더 쓰는 one-hot이 오히려 **작고 빠를 수** 있습니다. 상태 비트 하나가 "지금 이 상태인가"를 직접 나타내기 때문에, 각 비트의 다음 상태 논리는 그 상태로 들어오는 몇 개의 비트만 보면 됩니다. 디코딩 논리가 얕아져서 빨라집니다. 특히 FPGA는 LUT마다 FF가 짝지어 있어서 FF가 넉넉한 편이고, 속도를 정하는 것은 FF 개수보다 **논리의 깊이**입니다.

**ENUM_ENCODING으로 인코딩 지정하기 (Listing 7.6)**

```vhdl
type state_type is (ST0, ST1, ST2, ST3);
attribute ENUM_ENCODING: STRING;
attribute ENUM_ENCODING of state_type: type is "1000 0100 0010 0001";
signal PS, NS : state_type;
```

`ENUM_ENCODING` 속성은 열거형의 각 값에 쓸 비트 패턴을 직접 지정합니다. 위 코드는 ST0~ST3을 one-hot으로 강제합니다.

**one-hot에서 `when others`에 유효한 one-hot 값을 넣는 이유 (Listing 7.7)**

```vhdl
with PS select
    Y <= "1000" when ST0,
         "0100" when ST1,
         "0010" when ST2,
         "0001" when ST3,
         "1000" when others;     -- "0000"이 아님
```

one-hot에서는 **"0000"도 잘못된 패턴**입니다(1이 하나도 없음). 4비트로 만들 수 있는 16개 패턴 중 올바른 것은 4개뿐이고, 나머지 12개는 전부 잘못된 상태입니다. 기본값까지 one-hot 규칙(1이 정확히 하나)을 지키게 하면, 이 출력이 one-hot이라고 믿고 쓰는 뒤쪽 회로가 깨지지 않습니다. 그리고 `comb_proc`의 `when others => NS <= ST0;`와 같은 상태(ST0 = "1000")를 가리키게 맞춘 것입니다.

> **Vivado에서는 어떻게 하나요?**
> - **인코딩 지정:** Vivado에서는 상태 레지스터에 `FSM_ENCODING` 속성을 붙여서 인코딩 방식을 고릅니다(예: `"one_hot"`). 따로 지정하지 않으면(`auto`) Vivado가 알아서 고릅니다.
> - **`when others`만 믿으면 안 되는 이유:** 정상 동작에서는 절대 갈 수 없는 상태(예: one-hot의 `"0000"`)를 합성기는 "쓸 일이 없는 부분"으로 보고 지워 버릴 수 있습니다. 그러면 `when others`를 써 두었어도, 막상 잘못된 상태에 빠졌을 때 돌아오는 회로가 남아 있지 않을 수 있습니다.
> - **확실하게 복구하려면:** 상태 레지스터에 `FSM_SAFE_STATE` 속성을 붙입니다. 그러면 Vivado가 "잘못된 상태를 감지하면 정해 둔 상태로 되돌리는" 회로를 직접 넣어 줍니다.
> - **왜 중요한가:** 항공·우주 장비에서는 방사선 때문에 플립플롭 값이 저절로 뒤집히는 일(SEU, Single Event Upset)이 생길 수 있습니다. 그래서 잘못된 상태에서 복구하는 회로가 특히 중요합니다.
> - **리셋:** Vivado 문서(UG901)는 FSM에 비동기 리셋보다 **동기 리셋**을 권장합니다. 교재 예제는 비동기 리셋(`CLR`)을 쓰므로, Vivado로 실제 설계할 때는 이 점을 기억해 두면 좋습니다.

### 1.10 C 펌웨어의 switch-case 상태 머신과 비교

임베디드 C 개발자라면 `switch-case` 상태 머신을 많이 써 봤을 겁니다. 모양은 비슷하지만 동작은 꽤 다릅니다.

| | C `switch-case` FSM | VHDL FSM |
|---|---|---|
| 상태를 저장하는 곳 | RAM의 변수 | 플립플롭 (State Registers) |
| 상태가 바뀌는 시점 | `state = NEXT;` 대입문이 **실행되는 순간** | **클럭 에지**에서만 |
| 다음 상태 계산 | 그 case 코드가 실행될 때 한 번 | 조합 논리가 **항상, 계속** 계산 (NS) |
| 출력이 정해지는 시점 | 코드가 실행되는 순서대로 (부수 효과) | Moore: 에지 직후 PS를 따라 / Mealy: 입력이 바뀌는 즉시 |
| FSM 여러 개 | CPU 하나가 차례로 실행 | 각자 하드웨어로 **동시에** 동작 |

가장 큰 차이는 **"언제"** 입니다. C에서는 코드가 실행되는 순간 상태가 바뀌지만, VHDL에서는 다음 상태가 미리 계산되어 기다리고 있다가 클럭 에지에서 한꺼번에 넘어갑니다. 상태 머신을 "실행되는 코드"가 아니라 **"클럭마다 한 칸씩 움직이는 회로"** 로 보는 것이 Ch.7의 핵심입니다.

---

## 2. 구조적 모델링 (Chapter 8)

### 2.1 C의 모듈화와 비교

교재는 VHDL 모듈화를 C 함수에 빗대어 설명합니다(Table 8.1).

| C | VHDL |
|---|---|
| 함수 인터페이스 정하기 | entity |
| 함수가 하는 일 작성 | architecture |
| 프로토타입으로 함수 존재를 알림 | component 선언 |
| main에서 함수 호출 | component 인스턴스화(mapping) |

처음 이해하기에는 좋은 비유지만, 마지막 "호출"에서는 비유가 다릅니다(2.5절).

### 2.2 구조적 설계 4단계 (Example 22: 3비트 비교기)

```
 A_IN(2) ---+
            [x1: big_xnor]---- p1_out ----+
 B_IN(2) ---+                             |
 A_IN(1) ---+                             |
            [x2: big_xnor]---- p2_out ----+--[a1: big_and3]----> EQ_OUT
 B_IN(1) ---+                             |
 A_IN(0) ---+                             |
            [x3: big_xnor]---- p3_out ----+
 B_IN(0) ---+
```

각 비트를 XNOR로 비교(같으면 1)하고, 세 결과를 3입력 AND로 묶으면 3비트가 모두 같을 때만 `EQ_OUT = '1'`입니다.

| 단계 | 할 일 | 코드에서 |
|---|---|---|
| Step 1 | 최상위 entity 선언 (그림의 점선 경계를 지나는 신호 = 포트) | `entity my_compare is ...` |
| Step 2 | 사용할 하위 모듈 선언 | `architecture`와 `begin` 사이의 `component` 선언 |
| Step 3 | 모듈 사이를 잇는 내부 신호 선언 (점선 경계를 지나지 않는 신호) | `signal p1_out, p2_out, p3_out : std_logic;` |
| Step 4 | 하위 모듈 인스턴스화와 연결 | `begin` 아래의 `port map` |

```vhdl
-- Step 1
entity my_compare is
    port ( A_IN   : in  std_logic_vector(2 downto 0);
           B_IN   : in  std_logic_vector(2 downto 0);
           EQ_OUT : out std_logic);
end my_compare;

architecture ckt1 of my_compare is
    -- Step 2
    component big_xnor is
        port ( A, B : in  std_logic;
               F    : out std_logic);
    end component;
    component big_and3 is
        port ( A, B, C : in  std_logic;
               F       : out std_logic);
    end component;
    -- Step 3
    signal p1_out, p2_out, p3_out : std_logic;
begin
    -- Step 4
    x1: big_xnor port map (A => A_IN(2), B => B_IN(2), F => p1_out);
    x2: big_xnor port map (A => A_IN(1), B => B_IN(1), F => p2_out);
    x3: big_xnor port map (A => A_IN(0), B => B_IN(0), F => p3_out);
    a1: big_and3 port map (A => p1_out, B => p2_out, C => p3_out, F => EQ_OUT);
end ckt1;
```

`big_xnor`, `big_and3`의 entity와 architecture는 별도 파일로 프로젝트에 함께 넣어야 합니다.

### 2.3 entity 선언 vs component 선언

| | entity 선언 | component 선언 |
|---|---|---|
| 위치 | 독립된 설계 단위 (architecture와 짝) | 상위 모듈 architecture의 선언부 (`architecture` ~ `begin`) |
| 의미 | "이 블록의 인터페이스는 이렇다" (실제 정의) | "이런 인터페이스의 블록을 여기서 쓰겠다" (C의 프로토타입) |
| 작성 방법 | 직접 작성 | entity 선언을 복사해서 `entity` → `component`, 끝을 `end component;`로 |

elaboration 단계에서 도구가 component를 **같은 이름의 entity와 연결(binding)** 합니다. 그래서 component의 이름과 포트 이름은 entity와 맞아야 합니다.

> **벤더 라이브러리:** `library UNISIM; use UNISIM.VComponents.all;`을 쓰면 Xilinx가 제공하는 기본 블록의 component 선언이 들어 있어서, 직접 선언하지 않고 바로 인스턴스화할 수 있습니다. 제공 블록 목록은 7 Series Libraries Guide(UG953)에 정리되어 있습니다.
>
> **entity 직접 인스턴스화:** VHDL-93부터는 `x1: entity work.big_xnor port map (...);`처럼 component 선언 없이 entity를 바로 인스턴스화할 수도 있습니다. 선언을 두 번 쓰지 않아도 되고 이름이 어긋나기 어려운 것이 장점입니다.

### 2.4 direct mapping vs implied mapping

```vhdl
-- direct mapping (이름으로 연결): 순서를 바꿔도 됨
x1: big_xnor port map (A => A_IN(2), B => B_IN(2), F => p1_out);
x1: big_xnor port map (F => p1_out, B => B_IN(2), A => A_IN(2));   -- 같은 연결

-- implied mapping (순서로 연결): component 포트 순서와 정확히 맞아야 함
x1: big_xnor port map (A_IN(2), B_IN(2), p1_out);
```

| | direct (named) | implied (positional) |
|---|---|---|
| 장점 | 명시적, 순서 무관, 읽기 쉬움 | 코드가 짧음 |
| 단점 | 코드가 길어짐 | 포트 순서를 틀리면 **컴파일은 되는데 연결이 바뀜** |

같은 타입의 포트 두 개 순서를 바꿔 써도 컴파일러는 잡아 주지 못합니다. 그래서 **direct mapping이 실수에 강하고**, 실무에서는 거의 direct mapping만 쓴다고 합니다.

**`CLK => CLK`처럼 이름이 같아도 괜찮은 이유:** `=>`의 **왼쪽은 component 내부의 포트**, **오른쪽은 한 단계 위 계층의 신호**로 해석되기 때문입니다. 시스템 클럭을 연결할 때 흔히 보는 형태입니다.

### 2.5 인스턴스화는 함수 호출이 아니다

```
 C:    xnor(a2,b2); xnor(a1,b1); xnor(a0,b0);   -> one function body, run 3 times, one after another
 VHDL: x1, x2, x3                                -> three separate XNOR circuits, all working at once
```

- `port map`의 한 줄(`A => A_IN(2)`)은 **전선 하나**입니다. 블록의 핀 A를 상위 신호 A_IN(2)에 납땜하는 것과 같습니다.
- 인스턴스 하나는 **칩 하나를 보드에 올리는 것**입니다. `big_xnor`를 x1, x2, x3 세 번 쓰면 XNOR 회로가 **3개** 생기고, 셋이 동시에 동작합니다.
- C 함수는 코드 한 벌을 시간 순서대로 여러 번 실행하지만, VHDL 인스턴스는 **공간에 하드웨어를 복사**합니다. 인스턴스를 늘리면 그만큼 FPGA 자원을 씁니다.

### 2.6 generic: 회로의 크기를 정하는 상수

`port`가 동작 중에 계속 바뀌는 **신호**라면, `generic`은 회로를 만들 때 값이 정해지고 동작 중에는 바뀌지 않는 **상수 파라미터**입니다. `generic`은 신호가 아닙니다. 비트 폭, 깊이처럼 **하드웨어의 모양**을 정합니다.

```vhdl
entity gen_parity_check is
    generic ( n : positive );                          -- 입력 폭
    port ( x : in  std_logic_vector(n-1 downto 0);
           y : out std_logic );
end gen_parity_check;

architecture arch of gen_parity_check is
begin
    process(x)
        variable temp : std_logic;
    begin
        temp := '0';
        for i in x'range loop       -- for 루프는 11장에서 다룸
            temp := temp XOR x(i);
        end loop;
        y <= temp;
    end process;
end arch;
```

`n`은 **인스턴스를 만들 때** `generic map`으로 정해집니다(elaboration 시점, 합성 전). 같은 entity로 4비트짜리, 32비트짜리를 각각 만들 수 있습니다.

```vhdl
u4:  gen_parity_check generic map (n => 4)  port map (x => in4,  y => par4);
u32: gen_parity_check generic map (n => 32) port map (x => in32, y => par32);
```

### 2.7 코드 리뷰: 교재 Listing 8.7의 오류

교재의 Listing 8.7(4비트 패리티 체크)은 그대로는 **컴파일되지 않습니다.** 

```vhdl
-- 교재 (오류)
component gen_parity_check is
    generic ( std_logic : positive);                       -- ①
    port ( input  : in  std_logic_vector(N-1 downto 0);    -- ②
           output : out std_logic);                        -- ①, ②
end component;
...
cp1: my_parity_chk generic map (4) port map (input, output);   -- ③

-- 수정
component gen_parity_check is
    generic ( n : positive );
    port ( x : in  std_logic_vector(N-1 downto 0);
           y : out std_logic );
end component;
...
cp1: gen_parity_check generic map (4) port map (input, output);
```

1. **generic 이름이 `std_logic`:** 타입 이름을 상수 이름으로 써 버려서, 바로 아래 `output : out std_logic`의 `std_logic`이 타입이 아니라 이 상수를 가리키게 됩니다. → `n`으로 고칩니다.
2. **component 포트 이름이 entity와 다름:** entity `gen_parity_check`의 포트는 `x`, `y`인데 component는 `input`, `output`입니다. component는 **이름으로** entity와 연결되므로 바인딩에 실패합니다. → `x`, `y`로 고칩니다.
   - 참고로 `N-1`은 고치지 않아도 됩니다. generic을 `n`으로 바꾸면, VHDL은 **대소문자를 구분하지 않으므로** `N`과 `n`은 같은 이름입니다.
3. **인스턴스 이름이 자기 자신:** `my_parity_chk` 안에서 `my_parity_chk`를 인스턴스화하고 있습니다. → `gen_parity_check`로 고칩니다.

교재도 틀릴 수 있습니다. 코드를 읽을 때 확인하는 습관을 가지는 것이 좋습니다.

---

## 3. 레지스터와 RTL (Chapter 9)

### 3.1 레지스터와 RTL

교재는 **레지스터를 "D 플립플롭의 벡터 버전"** 으로 설명합니다. 8비트 레지스터는 같은 클럭을 받는 D 플립플롭 8개이고, 8개가 동시에 값을 받습니다.

**RTL(Register Transfer Level)** 은 회로를 "데이터가 **언제, 어느 레지스터에서 어느 레지스터로** 옮겨지는가"의 관점으로 보는 설계 방식입니다.

- **Register:** 값을 저장하는 부분 (플립플롭)
- **Transfer:** 레지스터와 레지스터 사이에서 다음에 저장할 값을 만들고 고르는 부분 (MUX, 연산기, 배선 = 조합 논리)
- **전송 순서 제어:** 어느 클럭에 어느 레지스터에 저장할지(load), 어느 입력을 고를지(select)는 보통 **FSM**이 정합니다. 데이터가 흐르는 부분을 **데이터 경로(data path)**, FSM을 **제어부(control)** 라고 부릅니다.

```
              SEL
               |
           +---v---+                    +-----------+
 D1_IN --->| 1     |                +-->| REG_A     |---> REG_A
           |  MUX  |-- s_mux_result-+   | LD = LDA  |
 D2_IN --->| 0     |                |   +-----------+
           +-------+                |   +-----------+
                                    +-->| REG_B     |---> REG_B
                                        | LD = LDB  |
                                        +-----------+
```

위 그림(Example 24)에서 REG_A, REG_B가 register, MUX와 배선이 transfer, SEL/LDA/LDB가 제어 신호입니다.

> "register = behavioral 모델, transfer = data-flow 모델"처럼 **코딩 스타일**과 헷갈리기 쉬운데, RTL은 코딩 스타일이 아니라 **회로 구조를 보는 관점**입니다. 같은 RTL 회로를 behavioral로도, structural로도 쓸 수 있습니다(3.3절).

### 3.2 load enable 레지스터 (Example 23)

```vhdl
reg: process(CLK)
begin
    if (rising_edge(CLK)) then
        if (LD = '1') then
            REG_OUT <= REG_IN;
        end if;              -- else 없음
    end if;
end process;
```

```
                 LD
                 |
             +---v---+          +--------+
 REG_IN ---->| 1     |          |        |
             |  MUX  |--------->| D    Q |----+----> REG_OUT
         +-->| 0     |          |        |    |
         |   +-------+   CLK -->|>       |    |
         |                      +--------+    |
         +------------------------------------+
```

`LD = '0'`이면 MUX가 FF 자신의 출력을 다시 넣어서 **값을 유지**합니다. FPGA에서는 이 MUX가 플립플롭의 **CE(Clock Enable) 핀**으로 들어갑니다.

**else가 없는데 왜 latch가 아니라 FF인가?** 저장 소자를 만드는 것은 바깥의 `rising_edge(CLK)`이고, 안쪽 `if (LD = '1')`에 else가 없다는 것은 "LD가 0이면 **다음 클럭 에지까지** 유지"라는 뜻입니다. 유지 여부를 클럭 에지에서만 판단하므로 enable 달린 FF가 됩니다. latch는 클럭 에지 조건이 **없는** 조합 process에서 else를 빠뜨렸을 때 생깁니다.

| 상황 | 결과 |
|---|---|
| 조합 process에서 else 누락 | **latch** (의도치 않은 메모리) |
| `rising_edge` 안에서 else 누락 | **FF + clock enable** (의도된 동작) |

**클럭 조건과 LD를 한 if로 합치지 않는 이유:** `if (rising_edge(CLK) and LD = '1')`로 써도 대부분의 합성기는 같은 CE 달린 FF를 만듭니다. 교재가 나눠 쓰라고 하는 이유는 **클럭 조건을 다른 조건과 섞지 않는 표준 템플릿**을 지키라는 것입니다. 즉, 클럭은 특별하게 다루라는 뜻입니다. 정말 위험한 것은 `clk_g <= CLK and LD;`처럼 **논리로 클럭을 만드는 것(gated clock)** 입니다. 클럭에 스큐와 글리치가 생기므로 권장하지 않습니다.

**sensitivity list에 REG_IN, LD가 없는 이유:** 둘 다 클럭 에지에서만 의미가 있는 **동기 입력**이라 process가 깨어날 필요가 없습니다. 클럭 process의 sensitivity list에는 `CLK`(와 비동기 리셋)만 들어갑니다.

### 3.3 같은 회로, 두 가지 스타일 (Example 24 vs 25)

3.1절의 회로(레지스터 2개 + 2:1 MUX)를 교재는 두 가지 스타일로 작성합니다. 두 예제는 entity(`ckt_rtl`)가 같고 **architecture만 다릅니다.** 포스트 1에서 "하나의 entity에 architecture가 여러 개 있을 수 있다"고 했던 것이 바로 이런 경우입니다.

**Example 24: behavioral (Listing 9.2)**

```vhdl
library IEEE;
use IEEE.std_logic_1164.all;

entity ckt_rtl is
    port ( D1_IN, D2_IN : in  std_logic_vector(7 downto 0);
           CLK, SEL     : in  std_logic;
           LDA, LDB     : in  std_logic;
           REG_A, REG_B : out std_logic_vector(7 downto 0));
end ckt_rtl;

architecture rtl_behavioral of ckt_rtl is
    signal s_mux_result : std_logic_vector(7 downto 0);   -- 중간 신호 (MUX 출력)
begin
    ra: process(CLK)                       -- 레지스터 A
    begin
        if (rising_edge(CLK)) then
            if (LDA = '1') then
                REG_A <= s_mux_result;
            end if;
        end if;
    end process;

    rb: process(CLK)                       -- 레지스터 B
    begin
        if (rising_edge(CLK)) then
            if (LDB = '1') then
                REG_B <= s_mux_result;
            end if;
        end if;
    end process;

    with SEL select                        -- 2:1 MUX
        s_mux_result <= D1_IN           when '1',
                        D2_IN           when '0',
                        (others => '0') when others;
end rtl_behavioral;
```

- 병행 문장이 3개입니다: 레지스터 process 2개(`ra`, `rb`)와 MUX를 만드는 `with ... select` 1개.
- 레지스터마다 process를 따로 둡니다. process들은 공유 신호 `s_mux_result`를 통해 서로 이어집니다.
- `(others => '0')`는 "모든 비트를 0으로"라는 뜻입니다. 0을 몇 개 써야 하는지 몰라도 되므로, 버스 폭이 바뀌어도 이 줄은 고칠 필요가 없습니다.

**Example 25: structural (Listing 9.3)**

MUX와 레지스터를 각각 독립된 entity로 만들고, `ckt_rtl`에서 component로 가져와 인스턴스화합니다. 교재 Listing 9.3은 `library`/`use` 절을 생략했는데, 한 파일에 entity를 여러 개 쓸 때는 **entity마다** 다시 써야 합니다(이 절은 바로 다음 설계 단위에만 적용됩니다). 아래 코드는 이를 넣었습니다.

```vhdl
-- 2:1 MUX
library IEEE;
use IEEE.std_logic_1164.all;

entity mux2t1 is
    port ( A, B  : in  std_logic_vector(7 downto 0);
           SEL   : in  std_logic;
           M_OUT : out std_logic_vector(7 downto 0));
end mux2t1;

architecture my_mux of mux2t1 is
begin
    with SEL select
        M_OUT <= A               when '1',
                 B               when '0',
                 (others => '0') when others;
end my_mux;

-- 8비트 레지스터 (Example 23과 같음)
library IEEE;
use IEEE.std_logic_1164.all;

entity reg8 is
    port ( REG_IN  : in  std_logic_vector(7 downto 0);
           LD, CLK : in  std_logic;
           REG_OUT : out std_logic_vector(7 downto 0));
end reg8;

architecture reg8 of reg8 is
begin
    reg: process(CLK)
    begin
        if (rising_edge(CLK)) then
            if (LD = '1') then
                REG_OUT <= REG_IN;
            end if;
        end if;
    end process;
end reg8;

-- 최상위: entity ckt_rtl은 Example 24와 같으므로 생략, architecture만 다름
architecture rtl_structural of ckt_rtl is
    -- component 선언
    component mux2t1
        port ( A, B  : in  std_logic_vector(7 downto 0);
               SEL   : in  std_logic;
               M_OUT : out std_logic_vector(7 downto 0));
    end component;
    component reg8
        port ( REG_IN  : in  std_logic_vector(7 downto 0);
               LD, CLK : in  std_logic;
               REG_OUT : out std_logic_vector(7 downto 0));
    end component;
    -- 중간 신호 선언
    signal s_mux_result : std_logic_vector(7 downto 0);
begin
    ra: reg8
        port map ( REG_IN  => s_mux_result,
                   LD      => LDA,
                   CLK     => CLK,
                   REG_OUT => REG_A );
    rb: reg8
        port map ( REG_IN  => s_mux_result,
                   LD      => LDB,
                   CLK     => CLK,
                   REG_OUT => REG_B );
    m1: mux2t1
        port map ( A     => D1_IN,
                   B     => D2_IN,
                   SEL   => SEL,
                   M_OUT => s_mux_result );
end rtl_structural;
```

Example 24의 process `ra`, `rb`가 여기서는 `reg8` 인스턴스 `ra`, `rb`가 되었고, `with ... select`는 `mux2t1` 인스턴스 `m1`이 되었습니다. 같은 `reg8`을 두 번 인스턴스화해서 레지스터 회로가 2개 생깁니다(2.5절).

두 코드는 **같은 회로**입니다.

| | behavioral (Ex.24) | structural (Ex.25) |
|---|---|---|
| 장점 | 한 파일에서 동작 전체가 보임, 코드가 짧음 | 블록을 재사용할 수 있음 (reg8을 2번), 계층이 회로도와 같음 |
| 단점 | 회로가 커지면 한 architecture가 비대해짐 | 선언(component, 내부 신호)이 많아 코드가 길어짐 |

교재가 Example 24에서 **레지스터마다 process를 따로** 둔 이유는 "기능별로 나누고 각 모델을 단순하게" 유지하기 위해서입니다. 레지스터 두 개를 한 process에 넣어도 동작은 같지만 읽기 어려워집니다. 교재는 단순한 모델을 주면 **합성기가 내 편이 된다**고 표현합니다. 모델이 복잡해지면 합성 결과를 예측하기 어려워지고 회로가 제대로 동작할 가능성도 낮아집니다.

---

## 4. 정리 (종합 예제)

Chapter 7~9의 내용을 하나로 묶어 봤습니다. 3.3절 Example 25의 데이터 경로(`mux2t1` 1개 + `reg8` 2개)에 **FSM(제어부)** 을 붙인 회로입니다. Example 25에서는 `SEL`, `LDA`, `LDB`를 바깥에서 넣어 줬지만, 여기서는 **FSM이 직접 만듭니다.** `START`가 들어오면 `D1_IN`을 `REG_A`에, 다음 클럭에 `D2_IN`을 `REG_B`에 저장하고 `DONE`을 올립니다.

하위 모듈 `reg8`과 `mux2t1`은 3.3절에서 만든 entity를 그대로 쓰고, 여기서는 component로 선언해서 가져다 씁니다.

```vhdl
-------------------------------------------------------------
-- 최상위: FSM(제어) + 구조적 데이터 경로  -- Ch.7 + Ch.8 + Ch.9
-------------------------------------------------------------
library IEEE;
use IEEE.std_logic_1164.all;

entity load_ctrl is
    port ( CLK, RESET   : in  std_logic;    -- RESET: 비동기, active-high
           START        : in  std_logic;
           D1_IN, D2_IN : in  std_logic_vector(7 downto 0);
           REG_A, REG_B : out std_logic_vector(7 downto 0);
           DONE         : out std_logic);
end load_ctrl;

architecture mixed of load_ctrl is
    -- [Ch.8] component 선언: 3.3절 Example 25의 reg8, mux2t1을 가져다 씀
    component reg8
        port ( REG_IN  : in  std_logic_vector(7 downto 0);
               LD, CLK : in  std_logic;
               REG_OUT : out std_logic_vector(7 downto 0));
    end component;

    component mux2t1
        port ( A, B  : in  std_logic_vector(7 downto 0);
               SEL   : in  std_logic;
               M_OUT : out std_logic_vector(7 downto 0));
    end component;

    -- [Ch.7] 상태 타입과 PS/NS
    type state_type is (ST_IDLE, ST_LOAD_A, ST_LOAD_B, ST_DONE);
    signal PS, NS : state_type;

    -- FSM → 데이터 경로 제어 신호
    signal s_sel, s_lda, s_ldb : std_logic;
    -- [Ch.9] 데이터 경로 내부 신호
    signal s_mux_result : std_logic_vector(7 downto 0);
begin
    ---------------- 제어부: FSM ----------------
    sync_proc: process(CLK, RESET)       -- NS는 넣지 않는다 (3-7)
    begin
        if (RESET = '1') then
            PS <= ST_IDLE;
        elsif (rising_edge(CLK)) then
            PS <= NS;
        end if;
    end process sync_proc;

    comb_proc: process(PS, START)
    begin
        -- pre-assign: 모든 Moore 출력의 기본값 (latch 방지)
        s_sel <= '0';  s_lda <= '0';  s_ldb <= '0';  DONE <= '0';

        case PS is
            when ST_IDLE =>
                if (START = '1') then NS <= ST_LOAD_A;
                else                  NS <= ST_IDLE;
                end if;
            when ST_LOAD_A =>
                s_sel <= '1';                -- D1_IN 선택
                s_lda <= '1';                -- REG_A에 저장
                NS    <= ST_LOAD_B;
            when ST_LOAD_B =>
                s_sel <= '0';                -- D2_IN 선택
                s_ldb <= '1';                -- REG_B에 저장
                NS    <= ST_DONE;
            when ST_DONE =>
                DONE <= '1';
                if (START = '0') then NS <= ST_IDLE;   -- START를 뗄 때까지 대기
                else                  NS <= ST_DONE;
                end if;
            when others =>
                NS <= ST_IDLE;
        end case;
    end process comb_proc;

    ---------------- 데이터 경로: 구조적 모델 ----------------
    m1: mux2t1
        port map ( A => D1_IN, B => D2_IN, SEL => s_sel, M_OUT => s_mux_result );

    ra: reg8
        port map ( REG_IN => s_mux_result, LD => s_lda, CLK => CLK, REG_OUT => REG_A );

    rb: reg8
        port map ( REG_IN => s_mux_result, LD => s_ldb, CLK => CLK, REG_OUT => REG_B );
end mixed;
```

`START = '1'`, `D1_IN = x"A5"`, `D2_IN = x"3C"`일 때 클럭 에지마다 이렇게 진행됩니다.

```
 edge   PS (after edge)   s_sel s_lda s_ldb   REG_A   REG_B   DONE
  1     ST_LOAD_A           1     1     0       -       -      0
  2     ST_LOAD_B           0     0     1      A5       -      0
  3     ST_DONE             0     0     0      A5      3C      1
  ...   ST_DONE (until START = '0', then ST_IDLE)
```

이 코드에 Chapter 7~9의 핵심이 모두 담겨 있습니다:
- **FSM 두 process 구조** - `sync_proc`(State Registers)와 `comb_proc`(다음 상태 + 출력)
- **Moore 출력과 pre-assign** - `s_sel`, `s_lda`, `s_ldb`, `DONE`은 상태에만 의존하고, 기본값으로 latch 방지
- **`when others`** - 정의되지 않은 상태에서 `ST_IDLE`로 복귀
- **component 선언과 direct mapping** - 3.3절의 `mux2t1`, `reg8`을 component로 가져와 `m1`, `ra`, `rb`로 인스턴스화
- **재사용** - 같은 `reg8`을 두 번 인스턴스화 (레지스터 회로 2개)
- **RTL 구조** - 데이터 경로(MUX + 레지스터 2개)를 FSM이 load/select 신호로 제어

---

## 마무리: chapter 7~9 핵심 정리

| 개념 | 핵심 내용 |
|---|---|
| **Moore FSM** | Next State Decoder(조합) + State Registers(FF) + Output Decoder(조합) |
| **2-process FSM** | `sync_proc` = 상태 레지스터, `comb_proc` = 다음 상태 + 출력. 코딩 규칙이 달라서 나눔 |
| **PS / NS** | FF가 되는 것은 PS뿐. NS는 모든 분기에서 대입되는 조합 신호 |
| **입력 종류** | Parallel(리셋 등, FF에 직접) vs State Transition(다음 상태 논리를 거침) |
| **pre-assign** | 출력 기본값을 먼저 대입해서 latch 방지 |
| **when others** | 정의되지 않은 상태에서 복귀. 합성기가 지울 수 있으니 확실히 하려면 FSM_SAFE_STATE |
| **Moore vs Mealy** | Moore는 상태만(에지 직후 변화), Mealy는 상태 + 입력(즉시 변화) |
| **상태 인코딩** | binary = ⌈log₂N⌉개 FF, one-hot = N개 FF지만 논리가 얕아 빠름. Vivado는 FSM_ENCODING |
| **component** | entity의 프로토타입. 이름과 포트로 entity와 연결됨 |
| **mapping** | direct(이름) 방식이 실수에 강함. `=>` 왼쪽 = 하위, 오른쪽 = 상위 |
| **인스턴스화** | 함수 호출이 아니라 하드웨어 복사. 3번 쓰면 회로 3개 |
| **generic** | 회로 모양을 정하는 상수. 인스턴스화할 때(합성 전) 결정 |
| **register / RTL** | 레지스터 = FF 벡터. RTL = 레지스터 + 사이의 조합 논리, 순서는 FSM이 제어 |
| **load enable** | `rising_edge` 안의 else 없는 if = FF + CE (latch 아님) |
| **클럭** | 클럭 조건은 다른 조건과 분리, 논리로 클럭을 만들지 않음 (enable 사용) |

---
