# front api 設計書

- [front api 設計書](#front-api-設計書)
  - [part](#part)
    - [type Part](#type-part)
    - [function getAllParts](#function-getallparts)
    - [function getAllPartsMock](#function-getallpartsmock)
  - [Unit](#unit)
    - [type Unit](#type-unit)
    - [function getAllUnits](#function-getallunits)
    - [function getAllUnitsMock](#function-getallunitsmock)
  - [Problem](#problem)
    - [type Problem](#type-problem)
    - [type Problem](#type-problem-1)
    - [type Testcase](#type-testcase)
    - [function getProblem](#function-getproblem)
    - [function getProblemMock](#function-getproblemmock)

## part

### type Part

```typescript
interface Part {
  id: string;
  name: string;
  // partの名前が入る
  status: number;
  // そのパートに属するユニットの完了数
}
```

### function getAllParts

```typescript
const getAllParts = (userId: number): Part[]
```

パートを全て返す。

### function getAllPartsMock

```typescript
const getAllPartsMock = (userId: number): Part[]
```

以下の userId でモックデータを返す。

- 1, 2, 3

## Unit

### type Unit

```typescript
interface Unit {
  id: string;
  name: string;
  status: number;
  partId: number;
  // そのユニットに属する問題の完了数
}
```

### function getAllUnits

```typescript
const getAllUnits = (userId: number, partId: number): Unit[]
```

partId に属するユニットを全て返す。

### function getAllUnitsMock

```typescript
const getAllUnitsMock = (userId: number, partId: number): Unit[]
```

## Problem

### type Problem

```typescript
interface ProblemStatus {
  id: string;
  partId: number;
  unitId: number;
  problemNumber: number;
  completed: boolean;
  // その問題が完了しているかどうか
  // 未着手または不正解であればfalse
  invalid: boolean;
  // その問題が不正解であるかどうか
  // 正解であればfalse
  submitted: boolean;
  // 正解不正解に関わらず、その問題を提出したかどうか
}
```

### type Problem

```typescript
interface Problem {
  statement: string;
  testcase: Testcase[];
  code: string;
}
```

### type Testcase

```typescript
interface Testcase {
  input: string[];
  output: string;
}
```

### function getProblem

```typescript
const getProblem = (userId: number, partId: number, unitId: number, problemNumber: number): Problem
```

partId, unitId, problemNumber に対応する問題を返す。

### function getProblemMock

```typescript
const getProblemMock = (userId: number, partId: number, unitId: number, problemNumber: number): Problem
```
