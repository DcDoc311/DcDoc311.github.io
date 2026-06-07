---
title: Free Range VHDL Ch.4~6
date: 2026-06-07
categories:
  - FPGA
tags:
  - process
  - architecture
  - data-flow
  - behavior
  - Operator
---
## 서문

지난 포스팅(Ch.1~3)에서 우리는 VHDL이 하드웨어를 기술하는 언어이며, entity와 architecture라는 두 가지 기본 설계 단위로 구성된다는 것을 배웠습니다.

이번 포스팅에서는 본격적으로 회로를 구현하는 방법을 다룹니다. Ch.4에서는 VHDL의 가장 중요한 특성인 **병행성(concurrency)** 과 이를 표현하는 세 가지 문장을, Ch.5에서는 순차 실행이 가능한 **프로세스(process)** 문장과 그 안에서 쓰이는 if/case 문을, Ch.6에서는 **연산자**와 **플립플롭 설계**에 대해 배웁니다. 

---

## 1. VHDL 프로그래밍 패러다임 (Chapter 4)

### 1.1 VHDL은 병행 언어다. 

C나 Java로 프로그래밍을 배운 사람은 코드를 위에서 아래로 읽고 그 순서대로 실행된다고 자연스럽게 생각합니다. 하지만 VHDL은 다릅니다. 저자가 매우 강조하는 부분입니다. 

아래 코드를 보겠습니다:

```vhdl
architecture my_circuit_arc of my_circuit is
    signal A_out, B_out, C_out : std_logic;
begin
    A_out <= A_1 and A_2;
    B_out <= B_1 or  B_2;
    C_out <= (not D_1) and B_2;
    E_out <= A_out or B_out or C_out;
end my_circuit_arc;
```

이 네 줄은 **위에서 아래로 순서대로 실행되지 않습니다.** 모두 동시에 실행됩니다. 그뿐만 아니라, 이 네 줄의 순서를 완전히 바꿔도 합성 결과는 100% 동일합니다. 이것이 VHDL이 하드웨어를 기술하는 방식입니다.

실제 디지털 회로를 생각해보면 당연합니다. AND 게이트, OR 게이트, NOT 게이트가 물리적으로 모두 동시에 동작하는 것처럼, VHDL 문장도 병행으로 동작합니다.

>VHDL 코드가 고수준 언어처럼 보이면 나쁜 VHDL일 가능성이 높습니다. 코드를 작성할 때 항상 "이 문장들이 동시에 실행된다면?" 이라고 자문해보세요.

### 1.2 신호 할당 연산자 `<=`

VHDL에서 신호 할당에는 `<=` 연산자를 사용합니다. C의 `=`와 달리, VHDL의 `<=`는 "이 신호는 오른쪽 표현식의 값에 **의존한다**"는 하드웨어적 관계를 나타냅니다.

```vhdl
F <= A and B;   -- F는 A AND B에 의존한다
```

오른쪽의 신호가 변경될 때마다 왼쪽 신호가 재평가됩니다. 이것이 게이트 동작과 개념이 일치합니다.

### 1.3 병행 문장의 세 가지 종류

#### ① 병행 신호 할당 (Concurrent Signal Assignment)

가장 단순한 형태입니다. 논리 방정식을 직접 표현합니다.

```vhdl
-- 3입력 NAND 게이트
entity my_nand3 is
port ( A, B, C : in  std_logic;
       F       : out std_logic);
end my_nand3;

architecture exa_nand3 of my_nand3 is
begin
    F <= NOT(A AND B AND C);
end exa_nand3;
```

**중간 신호(intermediate signal) 활용:**
복잡한 논리는 중간 신호를 활용하면 더 명확하게 표현할 수 있습니다. 중간 신호는 architecture 선언 영역에 선언하며, 모드 지정자(in/out)가 없습니다.

```vhdl
architecture f3_1 of my_ckt_f3 is
    signal A1, A2 : std_logic;  -- 중간 신호 (모드 없음)
begin
    A1 <= ((NOT L) AND (NOT M) AND N);  -- 중간 결과
    A2 <= L AND M;
    F3 <= A1 OR A2;
end f3_1;
```

중간 신호를 쓴다고 **하드웨어가 커지거나 복잡해지지 않습니다.** 합성기가 동일한 회로를 만들어냅니다. 모드 지정자(in/out)이 없기 때문에 신호가 오른쪽/왼쪽 (할당자/피할당자) 모두 가능합니다. 

#### ② 조건부 신호 할당 (Conditional Signal Assignment) — `when/else`

조건에 따라 서로 다른 값을 신호에 할당합니다. if-else와 유사하지만 **병행으로 실행**됩니다.

```vhdl
-- 문법
<target> <= <expression> when <condition> else
            <expression> when <condition> else
            <expression>;

-- 예제: 4:1 멀티플렉서
MX_OUT <= D3 when (SEL = "11") else
          D2 when (SEL = "10") else
          D1 when (SEL = "01") else
          D0 when (SEL = "00") else
          '0';
```

주의사항:
- 조건은 **위에서부터 순서대로** 평가되어 첫 번째 참인 조건만 적용됨.
- 마지막 `else` 없이 끝내면 **래치**가 유도될 수 있음.
- 작은따옴표는 1비트(`'1'`), 큰따옴표는 다중 비트(`"11"`)

#### ③ 선택 신호 할당 (Selected Signal Assignment) — `with/select`

단일 표현식의 값에 따라 신호를 할당합니다. switch-case와 유사합니다.

```vhdl
-- 문법
with <choose_expression> select
    target <= <value> when <choice>,
              <value> when <choice>,
              <value> when others;

-- 예제: 4:1 멀티플렉서
with SEL select
    MX_OUT <= D3  when "11",
              D2  when "10",
              D1  when "01",
              D0  when "00",
              '0' when others;
```

`when others`는 필수는 아니지만 항상 포함하는 것이 좋은 관행입니다. 수직 막대(`|`)를 사용해 여러 선택지를 OR로 묶을 수 있습니다:

```vhdl
-- 예제: 4비트 입력의 크기 판별 회로
with D_IN select
    SZ_OUT <= "100" when "0000"|"0001"|"0010"|"0011",
              "010" when "0100"|"0101"|"0110"|"0111"|"1000"|"1001",
              "001" when "1010"|"1011"|"1100"|"1101"|"1110"|"1111",
              "000" when others;
```

>  카르노맵이나 불 대수 정리 없이도, 진리표의 1이 되는 민텀(minterm)만 나열하면 됩니다. 연결 연산자(`&`)와 `with/select`를 조합하면 합성기가 최적화를 대신 해줍니다.

```vhdl
 t_sig <= (L & M & N);   -- 세 신호를 하나의 번들로 묶기
 with (t_sig) select
     F3 <= '1' when "001" | "110" | "111",
           '0' when others;
```

---

## 2. VHDL 아키텍처의 표준 모델 (Chapter 5)

### 2.1 세 가지 아키텍처 스타일

VHDL architecture를 작성하는 방법은 세 가지입니다:

| 스타일 | 핵심 도구 | 특징 |
|---|---|---|
| **데이터 흐름(data-flow)** | `<=`, `when/else`, `with/select` | 데이터가 어떻게 흐르는지 기술, 조합 논리에 적합 |
| **동작(behavioral)** | `process` | 회로가 어떻게 동작하는지 기술, 합성기에 구현 위임 |
| **구조적(structural)** | `component`, `port map` | 블랙박스 연결로 계층 설계, 모듈 재사용 |

실제 설계에서는 이 세 가지를 혼합해서 사용합니다. Ch.4까지는 데이터 흐름 스타일만 사용했고, 본 장부터는 동작 스타일을 배웁니다.

### 2.2 프로세스 문장 (순차 실행)

프로세스는 VHDL 동작 모델링의 핵심입니다. 프로세스 안의 문장들은 모두 **순차 실행**됩니다. 

```vhdl
label: process(sensitivity_list) is
    -- 선언 영역: 변수 등
begin
    -- 순차 문장들
end process label;
```

**프로세스의 이중성을 이해하는 것이 중요합니다:**

```
architecture 본체 (모두 병행 실행)
    ├── 신호 할당문 A     ← 병행
    ├── process P1        ← 병행
    │       ├── 문장 1    ← P1 내부는 순차
    │       ├── 문장 2    ← P1 내부는 순차
    │       └── 문장 3    ← P1 내부는 순차
    └── process P2        ← P1과 병행
            ├── 문장 1    ← P2 내부는 순차
            └── 문장 2    ← P2 내부는 순차
```

**감도 목록(sensitivity list):** 프로세스는 감도 목록에 있는 신호가 변경될 때만 실행됩니다. 감도 목록에서 누락된 신호가 있으면 시뮬레이션과 합성 결과가 달라질 수 있습니다.

같은 XOR 게이트를 데이터 흐름 스타일과 동작 스타일로 각각 구현하면:

```vhdl
-- 데이터 흐름 스타일
architecture dataflow of my_xor is
begin
    F <= A XOR B;   -- A나 B가 변할 때마다 F 재평가
end dataflow;

-- 동작 스타일
architecture behav of my_xor is
begin
    xor_proc: process(A, B) is
    begin
        F <= A XOR B;   -- A나 B가 감도 목록에 있으므로 동일한 동작
    end process xor_proc;
end behav;
```

두 코드는 완전히 동일한 하드웨어를 생성합니다.

>  프로세스를 거대한 하나의 덩어리로 만들려는 유혹을 참으세요. 복잡한 기능은 **여러 개의 단순한 프로세스**로 나누세요. 단순한 VHDL 모델이 합성기에게 더 명확하고, 더 효율적인 하드웨어를 만들어냅니다.

### 2.3 if 문 — 조건부 신호 할당의 순차 버전

`if` 문은 프로세스 내부에서만 사용 가능한 순차 문장입니다. `when/else`와 기능적으로 동일하지만, **순차 실행**이며 **중첩(nesting)이 가능**합니다.

```vhdl
-- 문법
if (condition) then
    <sequential statements>
elsif (condition) then    -- 'else if' 아님! 반드시 'elsif'
    <sequential statements>
else
    <sequential statements>
end if;
```

**8:1 MUX 구현 예제:**

```vhdl
my_mux: process(Data_in, SEL)
begin
    if    (SEL = "111") then F_CTRL <= Data_in(7);
    elsif (SEL = "110") then F_CTRL <= Data_in(6);
    elsif (SEL = "101") then F_CTRL <= Data_in(5);
    elsif (SEL = "100") then F_CTRL <= Data_in(4);
    elsif (SEL = "011") then F_CTRL <= Data_in(3);
    elsif (SEL = "010") then F_CTRL <= Data_in(2);
    elsif (SEL = "001") then F_CTRL <= Data_in(1);
    elsif (SEL = "000") then F_CTRL <= Data_in(0);
    else                     F_CTRL <= '0';
    end if;
end process my_mux;
```

번들의 개별 비트 접근: `Data_in(7)`처럼 인덱스를 괄호로 지정합니다.

**if 중첩 예제 — 칩 인에이블이 있는 8:1 MUX:**

```vhdl
my_mux: process(SEL, Data_in, CE)
begin
    if (CE = '1') then       -- 바깥 if: 칩 인에이블 체크
        case (SEL) is        -- 안쪽 case: 선택 로직
            when "000"  => F_CTRL <= Data_in(0);
            when "001"  => F_CTRL <= Data_in(1);
            -- ... 생략 ...
            when others => F_CTRL <= '0';
        end case;
    else
        F_CTRL <= '0';
    end if;
end process my_mux;
```

if 안에 case를, case 안에 if를 중첩할 수 있습니다. 이것이 동작 모델링이 데이터 흐름 모델링보다 강력한 이유 중 하나입니다.

### 2.4 case 문 — 선택 신호 할당의 순차 버전

`case` 문도 프로세스 내부에서만 사용 가능합니다. `with/select`의 순차 버전입니다.

```vhdl
-- 문법
case (expression) is
    when choice =>
        <sequential statements>
    when choice =>
        <sequential statements>
    when others =>
        <sequential statements>
end case;
```

```vhdl
-- 예제: 논리 함수 구현
signal ABC : std_logic_vector(2 downto 0);

ABC <= A & B & C;   -- 연결 연산자로 입력들을 하나의 번들로 묶기

my_proc: process(ABC)
begin
    case (ABC) is
        when "100"  => F_OUT <= '1';
        when "011"  => F_OUT <= '1';
        when "111"  => F_OUT <= '1';
        when others => F_OUT <= '0';
    end case;
end process my_proc;
```

### 2.5 래치 경고 — 가장 많이 마주치는 합성 경고

**조합 논리를 설계할 때** if/case 문에서 모든 경우에 출력을 할당하지 않으면, 합성기는 "래치(latch)"를 생성합니다.

```vhdl
-- 의도하징 않은 래치가 생성됨 — else가 없어서 EN='0'일 때 Y 값이 유지됨.
process(A, EN)
begin
    if (EN = '1') then
        Y <= A;
    end if;     -- EN='0'이면 Y에 무엇을 할당할지 정하지 않음. 래치
end process;

-- 올바른 방법 — 기본값 먼저 설정
process(A, EN)
begin
    Y <= '0';           -- 기본값 먼저
    if (EN = '1') then
        Y <= A;         -- 조건 만족 시 덮어씀
    end if;
end process;
```

Vivado에서 `WARNING: Inferred latch`가 뜨면 반드시 확인하세요. 의도한 경우는 드물고, 대부분 버그입니다.

### 2.6 병행 문장 vs 순차 문장 비교표

| | 병행 문장 | 순차 문장 |
|---|---|---|
| **사용 위치** | architecture 본체 | process 내부 |
| **실행 방식** | 모두 동시 | 위 -> 아래 순서 |
| **신호 할당** | `<=` | `<=` (동일 표기, 다른 동작) |
| **조건부** | `when/else` | `if/elsif/else` |
| **선택** | `with/select` | `case/when` |
| **중첩** | 불가 | 가능 |

---

## 3. VHDL 연산자와 순차 회로 (Chapter 6)

### 3.1 연산자 전체 목록

VHDL 연산자는 우선순위 순서로 일곱 가지 그룹으로 분류됩니다.

| 그룹 | 연산자 |
|---|---|
| 지수, 절댓값 | `**`, `abs` |
| 논리 | `and`, `or`, `nand`, `nor`, `xor`, `xnor`, `not` |
| 곱셈류 | `*`, `/`, `mod`, `rem` |
| 덧셈류 | `+`, `-` |
| 단항 | `+`, `-` |
| 연결·시프트·회전 | `&`, `sll`, `srl`, `sla`, `sra`, `rol`, `ror` |
| 관계 | `=`, `/=`, `<`, `<=`, `>`, `>=` |

> 연산자 우선순위를 암기하는 것보다 **괄호를 적극적으로 사용**하는 것이 훨씬 낫습니다. 명확한 코드가 영리한 코드보다 낫습니다.

### 3.2 연결 연산자 `&`

연결 연산자는 실무에서 매우 자주 사용됩니다. 벡터를 이어 붙이거나, 특정 비트를 0으로 패딩하거나, 개별 신호를 하나의 번들로 묶을 때 사용합니다.

```vhdl
signal A_val, B_val : std_logic_vector(3 downto 0);
signal C_val        : std_logic_vector(5 downto 0);
signal D_val        : std_logic_vector(7 downto 0);

C_val <= A_val & "00";           -- A_val(3:0) + "00"     -> 6비트
C_val <= "11" & B_val;           -- "11" + B_val(3:0)     -> 6비트
C_val <= '1' & A_val & '0';      -- 1비트 + 4비트 + 1비트   -> 6비트
D_val <= A_val & B_val;          -- 4비트 + 4비트          -> 8비트
```

>  **좌시프트를 `sll` 대신 `&`로 구현하기:** 일부 합성기에서 시프트 연산자 지원이 불안정하므로, 실무에서는 연결 연산자로 시프트를 구현하는 것이 더 안전합니다:

 ```vhdl
 -- 2비트 좌시프트
 Y <= A(5 downto 0) & "00";
 ```

### 3.3 mod vs rem (음수에서 주의)

두 연산자 모두 정수 나머지를 구하지만, 음수에서 결과가 다릅니다:

| 표현식 | `rem` 결과 | `mod` 결과 |
|---|---|---|
| `8 op 5` | 3 | 3 |
| `-8 op 5` | **-3** | **2** |
| `8 op -5` | **3** | **-2** |
| `-8 op -5` | -3 | -3 |

- `rem`: 결과의 부호가 **피제수(왼쪽)** 를 따름
- `mod`: 결과의 부호가 **제수(오른쪽)** 를 따름

**음수를 다룰 때는 `mod`를 피하세요.** 직관과 반대되는 결과가 나옵니다.

### 3.4 1~6장 정리 (Chapter 6.7)

6장은 지금까지 배운 모든 VHDL 문장을 한 표로 정리합니다:

| 유형 | 문장 | 문법 예시 | 위치 |
|---|---|---|---|
| 병행 | 신호 할당 | `F <= A and B;` | architecture 본체 |
| 병행 | 조건부 신호 할당 | `Y <= A when (SEL="1") else B;` | architecture 본체 |
| 병행 | 선택 신호 할당 | `with SEL select Y <= A when "1", B when others;` | architecture 본체 |
| 병행 | 프로세스 | `lbl: process(A,B) begin ... end process lbl;` | architecture 본체 |
| 순차 | 신호 할당 | `F <= A and B;` | process 내부 |
| 순차 | if 문 | `if (c) then ... elsif (c) then ... else ... end if;` | process 내부 |
| 순차 | case 문 | `case (e) is when v => ...; when others => ...; end case;` | process 내부 |

### 3.5 순차 회로와 플립플롭  

Chapter 1~5까지 다룬 회로는 모두 **조합 논리** 회로였습니다. 정보를 저장하지 못하는 회로들입니다. 이제부터 **순차 회로**에서 상태를 저장하는 회로를 다룹니다.

**VHDL에서 메모리를 유도하는 원리:**

```vhdl
process(CLK)
begin
    if rising_edge(CLK) then
        Q <= D;
    end if;
    -- else가 없다! -> CLK 상승 에지 외에는 Q가 변하지 않음
    -- -> Q는 이전 값을 "기억"해야 함 -> 플립플롭 유도
end process;
```

`if` 조건이 거짓일 때 출력에 무엇을 할당할지 지정하지 않으면, VHDL 합성기는 "이전 값을 유지해야 한다"고 판단하여 **메모리 요소(플립플롭)** 를 삽입합니다.

즉, **`if`에 `else`가 없으면 메모리 요소가 생긴다.** 입니다.

### 3.6 플립플롭 설계 표준 템플릿

실무에서 반드시 익혀야 할 4가지 패턴입니다. 이 패턴들은 FSM 설계의 기반이 됩니다.

**패턴 1: 기본 D 플립플롭 (상승 에지 트리거)**

```vhdl
process(CLK)
begin
    if rising_edge(CLK) then
        Q <= D;
    end if;
end process;

-- rising_edge(CLK)와 동일한 표현
-- if (CLK'event and CLK = '1') then
```

**패턴 2: 동기 세트/리셋 (권장되는 방식)**

동기 리셋은 클록 에지에서만 적용됩니다. 타이밍 분석이 단순해지고 FPGA 합성 결과가 예측 가능합니다.

```vhdl
process(CLK)
begin
    if rising_edge(CLK) then
        if (RST = '1') then   -- 동기: 클록 에지 안에서만 처리
            Q <= '0';
        else
            Q <= D;
        end if;
    end if;
end process;
```

**패턴 3: 비동기 리셋 (클록과 무관하게 즉시 적용)**

비동기 리셋은 클록과 관계없이 즉시 동작합니다. **감도 목록에 리셋 신호를 포함**해야 하며, **if 문의 최상단에 배치**해야 합니다.

```vhdl
process(CLK, RST)       -- RST를 감도 목록에 반드시 포함
begin
    if (RST = '1') then          -- 비동기: if 최상단에 배치
        Q <= '0';
    elsif rising_edge(CLK) then  -- 클록은 elsif로
        Q <= D;
    end if;
end process;
```

**패턴 4: 액티브 로우 비동기 세트 (하강 에지 트리거)**

```vhdl
process(S, CLK)
begin
    if (S = '0') then              -- 액티브 로우: S='0'일 때 세트
        Q <= '1';
    elsif falling_edge(CLK) then   -- 하강 에지 트리거
        Q <= D;
    end if;
end process;
```

>  **동기 vs 비동기 선택 가이드:**
> - **동기 리셋이 권장됩니다.** 타이밍 제약이 단순하고, 합성 도구가 최적화하기 쉽습니다.
> - **비동기 리셋은** 전원 인가 직후 확실한 초기 상태가 필요할 때, 또는 하드웨어 리셋 요구사항이 명시된 경우에 사용합니다.
> - Xilinx FPGA에서는 DSP, BRAM, 시프트 레지스터의 리셋 방식이 자원 활용에 영향을 줍니다.

### 3.7 out 포트는 오른쪽에 쓸 수 없다 (중간 신호 패턴)

entity에서 `out`으로 선언된 포트는 신호 할당의 **오른쪽에 나타날 수 없습니다**. T 플립플롭처럼 현재 출력을 읽어 다음 출력을 계산해야 하는 경우에 문제가 됩니다.

```vhdl
-- 잘못된 코드 - Q(out)를 오른쪽에 사용
elsif rising_edge(CLK) then
    Q <= T XOR Q;   -- 오류! Q는 out 포트라 오른쪽에 쓸 수 없음
end if;
```

해결책은 **중간 신호** 패턴입니다:

```vhdl
-- 올바른 코드 — 중간 신호 t_tmp 사용
architecture my_t_ff_s of t_ff_s is
    signal t_tmp : std_logic;   -- 중간 신호 선언
begin
    tff: process(S, CLK)
    begin
        if (S = '0') then
            t_tmp <= '1';
        elsif rising_edge(CLK) then
            t_tmp <= T XOR t_tmp;   -- 중간 신호는 양쪽 모두 가능
        end if;
    end process tff;

    Q <= t_tmp;    -- 마지막에 병행 할당으로 out 포트에 연결
end my_t_ff_s;
```

이 패턴은 VHDL에서 매우 광범위하게 사용됩니다. `buffer` 모드 지정자로 우회하는 방법도 있지만, **절대 쓰지 마세요.** 중간 신호 패턴이 표준입니다.

---

## 4부. 정리 (종합 예제)
Chapter 1~6의 내용을 집약한 완전한 VHDL 모듈 예제입니다. 비동기 리셋이 있는 8비트 레지스터와, 출력을 다시 읽어 연산하는 8비트 카운터를 함께 구현합니다.

```vhdl
library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

-- ─── Entity ─────────────────────────────────────────────────────
entity reg_and_counter is
port (
    CLK     : in  std_logic;                      -- 시스템 클록
    RST     : in  std_logic;                      -- 비동기 리셋 (액티브 하이)
    LOAD    : in  std_logic;                      -- 로드 인에이블
    UP      : in  std_logic;                      -- 업 카운트 인에이블
    D_IN    : in  std_logic_vector(7 downto 0);   -- 병렬 입력
    REG_OUT : out std_logic_vector(7 downto 0);   -- 레지스터 출력
    CNT_OUT : out std_logic_vector(7 downto 0)    -- 카운터 출력
);
end reg_and_counter;

-- ─── Architecture ───────────────────────────────────────────────
architecture rtl of reg_and_counter is
    signal cnt_reg : unsigned(7 downto 0);   -- 중간 신호: 카운터 내부값
begin

    -- 1. 8비트 레지스터 (비동기 리셋, 동기 로드)
    reg_proc: process(CLK, RST)
    begin
        if (RST = '1') then  -- 비동기 리셋: 감도 목록에 포함, 최상단 배치
            REG_OUT <= (others => '0');
        elsif rising_edge(CLK) then
            if (LOAD = '1') then
                REG_OUT <= D_IN;
            end if;
        end if;
    end process reg_proc;

    -- 2. 8비트 업 카운터 (비동기 리셋)
    --    cnt_reg: out 포트가 아닌 중간 신호 사용 -> 오른쪽에서도 읽기 가능
    cnt_proc: process(CLK, RST)
    begin
        if (RST = '1') then
            cnt_reg <= (others => '0');
        elsif rising_edge(CLK) then
            if (UP = '1') then
                cnt_reg <= cnt_reg + 1;  -- 중간 신호이므로 오른쪽에서 읽기 가능
            end if;
        end if;
    end process cnt_proc;

    -- 3. 중간 신호를 out 포트에 연결 (병행 신호 할당)
    CNT_OUT <= std_logic_vector(cnt_reg);

end rtl;
```

이 코드에 Chapter 4~6의 핵심이 모두 담겨 있습니다:
- **두 개의 process** - 서로 병행으로 실행
- **비동기 리셋 패턴** - 감도 목록에 RST 포함, if 최상단 배치
- **중간 신호 패턴** -  `cnt_reg`로 out 포트 제약 우회
- **numeric_std** - 산술 연산(`+ 1`)을 위한 `unsigned` 타입
- **타입 변환** - `std_logic_vector(cnt_reg)`로 명시적 변환

---

## 마무리: chapter 4~6 핵심 정리

| 개념                | 핵심 내용                                   |
| ----------------- | --------------------------------------- |
| **병행 실행**         | architecture 본체의 문장 순서는 합성 결과에 무관       |
| **when/else**     | 병행 조건부 할당. 마지막 `else` 필수 (래치 방지)        |
| **with/select**   | 병행 선택 할당. `when others` 항상 포함           |
| **process**       | 병행 문장이지만 내부는 순차 실행. 감도 목록 주의            |
| **if 문**          | process 내부. `elsif` (else if 아님). 중첩 가능 |
| **case 문**        | process 내부. `when others` 권장. 중첩 가능     |
| **래치 주의**         | 조합 논리 if/case에서 else 없으면 래치 생성          |
| **rising_edge()** | 클록 에지 감지. `CLK'event and CLK='1'`과 동일   |
| **동기 리셋**         | rising_edge 안에서 처리. 감도 목록에 CLK만         |
| **비동기 리셋**        | if 최상단에서 처리. 감도 목록에 CLK + RST           |
| **중간 신호**         | out 포트를 오른쪽에 쓰려면 중간 신호 + 병행 할당으로 연결     |
| **& 연산자**         | 벡터 연결, 개별 신호 묶기, 시프트 구현에 광범위 사용         |
| **mod vs rem**    | 음수에서 결과 부호 다름. 음수엔 mod 지양               |
