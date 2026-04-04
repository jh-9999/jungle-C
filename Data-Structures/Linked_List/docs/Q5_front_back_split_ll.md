# Q5 `frontBackSplitLinkedList`

## 이 문서를 읽고 나면 할 수 있어야 하는 것
- 하나의 연결리스트를 front 절반과 back 절반으로 나눈다는 뜻을 설명할 수 있다.
- 홀수 개일 때 extra element가 front로 간다는 규칙을 정확히 해석할 수 있다.
- 이 스켈레톤에서 결과 리스트와 원본 리스트의 노드 소유권을 왜 조심해야 하는지 이해할 수 있다.
- 비슷한 분할 문제를 봤을 때 기준 개수와 결과 계약을 먼저 읽을 수 있다.

## 문제 문장 쉬운 해석
- 원래 리스트 하나를 앞 절반과 뒤 절반으로 나누어 두 개의 결과 리스트를 만드는 문제입니다.
- 노드 수가 홀수라면 가운데 쪽 extra element는 앞 리스트가 가져야 합니다.
- 예를 들어 `2 3 5 6 7`은 front가 `2 3 5`, back이 `6 7`이 됩니다.

## 실제 기준 소스
- 문제 원문: `Linked Lists Questions.pdf` 5번
- 실제 구현 대상: [Q5_A_LL.c](/Users/bruce/krafton_jungle_C/data_structures_docker/Data-Structures/Linked_List/Q5_A_LL.c)
- 실제 함수 시그니처:

```c
void frontBackSplitLinkedList(LinkedList *ll, LinkedList *resultFrontList, LinkedList *resultBackList);
```

## 이 파일 전체 구조와 호출 흐름

```text
choice 1 -> insertNode(&ll, ll.size, i) -> printList(&ll)
choice 2 -> frontBackSplitLinkedList(&ll, &resultFrontList, &resultBackList)
         -> printList(&resultFrontList)
         -> printList(&resultBackList)
         -> removeAllItems(&ll)
         -> removeAllItems(&resultFrontList)
         -> removeAllItems(&resultBackList)
```

### 이 함수만 채우면 되는 이유
- 원본 리스트 입력과 결과 출력은 이미 준비되어 있습니다.
- 여러분은 "어디까지가 front인지"와 "결과 리스트들이 어떤 노드를 가져야 하는지"를 구현하면 됩니다.

## 이미 주어진 helper 함수와 계약

### `insertNode`
- 결과 리스트를 새로 채울 때 사용할 수 있는 helper입니다.
- `resultFrontList`와 `resultBackList`에 순서를 유지하며 복사해 넣는 방식으로 생각할 수 있습니다.

### `printList`
- split 직후 결과 리스트 둘을 출력하므로, front와 back이 올바른 순서와 길이를 가져야 합니다.

### `removeAllItems`
- 매우 중요한 힌트입니다.
- `main()`은 `ll`, `resultFrontList`, `resultBackList` 세 리스트 모두에 대해 `removeAllItems()`를 호출합니다.
- 따라서 세 리스트가 같은 노드를 동시에 공유하면 double free 위험이 있습니다.

## 내가 구현할 함수의 계약

### 입력
- 원본 리스트 `ll`
- 결과를 담을 빈 리스트 `resultFrontList`
- 결과를 담을 빈 리스트 `resultBackList`

### 바꿔야 하는 것
- `resultFrontList`
- `resultBackList`
- 필요하다면 원본 리스트 `ll`의 상태도 ownership에 맞게 정리

### 함수 종료 뒤 반드시 참이어야 하는 것
- front 리스트는 앞 절반을 가진다.
- back 리스트는 뒤 절반을 가진다.
- 원본 순서는 각 결과 리스트 안에서 유지된다.
- 홀수 개일 때 extra element는 front로 간다.
- 세 리스트가 free 단계에서 충돌하지 않도록 ownership이 일관되어야 한다.
- `resultFrontList->size`와 `resultBackList->size`는 실제 담긴 노드 수와 일치해야 한다.

## 먼저 알아야 할 용어

### front half
- 쉬운 말: 앞 절반입니다.
- 이 문제에서는 홀수 개라면 하나 더 많이 가져갈 수 있습니다.

### back half
- 쉬운 말: 뒤 절반입니다.
- front가 가져간 나머지를 뒤에서부터 이어받습니다.

### ownership(소유권)
- 쉬운 말: 어떤 리스트가 어떤 노드를 책임지고 가지고 있는지에 대한 약속입니다.
- 이 문제에서는 특히 중요합니다. 같은 노드를 여러 리스트가 동시에 소유하면 free할 때 문제가 납니다.

## 핵심 개념 1: split 기준 개수
- 쉬운 말: 전체 길이에서 front가 몇 개를 가져갈지 먼저 정하면 나머지는 자동으로 back입니다.
- 정확한 뜻: 길이 `n`일 때 front 개수는 보통 `(n + 1) / 2`로 생각하면 홀수에서 앞쪽이 하나 더 많아집니다.
- 코드에서 어디에 쓰이나: `ll->size`가 이미 제공되므로 개수 기준 사고가 특히 자연스럽습니다.

### 예시
- 길이 5: front 3개, back 2개
- 길이 4: front 2개, back 2개

## 핵심 개념 2: 원본 순서를 유지해야 한다
- 쉬운 말: front와 back 각각 안에서 노드 순서가 뒤집히면 안 됩니다.
- 정확한 뜻: 결과 리스트는 원본 리스트의 앞부분과 뒷부분을 순서대로 가져야 합니다.
- 코드에서 어디에 쓰이나: index를 기준으로 앞쪽 일부를 front, 나머지를 back으로 보거나, slow/fast 포인터 관점으로도 이해할 수 있습니다.

## 핵심 개념 3: 이 스켈레톤에서는 ownership을 꼭 의식해야 한다
- 쉬운 말: 원본 노드를 그대로 결과 리스트가 같이 가리키게 해 두면 free할 때 위험합니다.
- 정확한 뜻: `main()`이 세 리스트 모두에 `removeAllItems()`를 호출하므로 노드 공유 상태가 남아 있으면 double free가 발생할 수 있습니다.
- 코드에서 어디에 쓰이나: 구현 시 "결과 리스트에 새 노드를 채우는 방식" 또는 "원본 노드를 결과로 넘긴 뒤 원본을 비우는 방식"처럼 ownership을 일관되게 잡아야 합니다.

### 아주 중요한 해석
- 문제 원문은 "split"이라고만 말하고 ownership 방식을 강제하지 않습니다.
- 하지만 실제 스켈레톤은 free 흐름 때문에 ownership을 명확히 정해야 합니다.
- 따라서 구현할 때는 "세 리스트가 동시에 같은 노드를 소유하지 않는다"를 반드시 지켜야 합니다.

## 단계별 예시와 ASCII 포인터 그림

원본:

```text
head
 |
 v
[2| ] -> [3| ] -> [5| ] -> [6| ] -> [7|NULL]
```

길이 5이므로 front가 3개, back이 2개입니다.

결과:

```text
front: [2| ] -> [3| ] -> [5|NULL]
back : [6| ] -> [7|NULL]
```

## 손추적 표

| 전체 길이 | front가 가져갈 개수 | back이 가져갈 개수 | 분할 경계 뒤 첫 값 |
| --- | --- | --- | --- |
| 5 | 3 | 2 | 6 |
| 4 | 2 | 2 | 세 번째 노드 |
| 1 | 1 | 0 | 없음 |

## 초급자가 자주 묻는 질문과 답

### Q1. 왜 홀수 개면 front가 하나 더 가져가나요
- 문제 원문이 그렇게 요구합니다.
- 따라서 가운데 느낌의 extra element는 앞쪽에 포함됩니다.

### Q2. 원본 리스트와 결과 리스트가 같은 노드를 함께 가리켜도 되나요
- 이 스켈레톤에서는 매우 조심해야 합니다.
- `main()`이 세 리스트 모두를 free하므로 같은 노드를 여러 리스트가 소유하면 위험합니다.

### Q3. 꼭 `size`를 써야 하나요
- 실제 구현 방식은 여러 가지가 있을 수 있습니다.
- 다만 이 스켈레톤에는 `size`가 이미 있으므로 개수 기준으로 이해하는 것이 초급자에게 가장 직관적입니다.

### Q4. slow/fast 포인터도 사용할 수 있나요
- 개념적으로는 좋은 방법입니다.
- 비슷한 문제로 전이할 때 도움이 됩니다.
- 다만 이 문제를 읽는 첫 단계에서는 `size` 기준 설명이 더 쉽습니다.

## 헷갈리기 쉬운 오해
- split은 정렬 문제가 아닙니다.
- front와 back은 값을 기준으로 나누는 것이 아니라 "위치" 기준으로 나눕니다.
- 결과 리스트 둘이 원본 노드를 동시에 공유하면 안 됩니다.

## 경계 상황
- 빈 리스트
- 노드 1개
- 짝수 길이
- 홀수 길이
- 원본이 이미 아주 짧은 경우

## 수동 테스트 케이스

### 빈 리스트
- 입력: `Empty`
- 확인할 것: front와 back 모두 `Empty`

### 노드 1개
- 입력: `5`
- 확인할 것: front는 `5`, back은 `Empty`

### 짝수 길이
- 입력: `2 4 6 8`
- 확인할 것: front는 `2 4`, back은 `6 8`

### 홀수 길이
- 입력: `2 3 5 6 7`
- 확인할 것: front는 `2 3 5`, back은 `6 7`

## 비슷한 문제로 전이하는 포인트
- `splitMiddle`, `splitHalf`, `frontBackSplit`, `splitList` 같은 문제는 비슷한 패턴입니다.
- 먼저 확인할 것:
- 홀수일 때 extra element를 어느 쪽에 주는가
- 원본 노드를 복사하는지, 이동하는지
- 결과가 리스트 둘인지, middle node까지 포함한 셋인지
- free나 ownership 제약이 있는지

## self-check
- 홀수 길이에서 front가 몇 개를 가져가는지 설명할 수 있는가?
- 이 문제에서 ownership을 왜 신경 써야 하는지 말할 수 있는가?
- 원본 순서를 front와 back 각각에서 유지해야 한다는 점을 이해했는가?
- `size` 기준 사고와 slow/fast 포인터 관점이 어떻게 연결되는지 설명할 수 있는가?
