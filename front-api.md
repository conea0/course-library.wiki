# front api 設計書

mock は@/mock/index から全て import できる。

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
    - [type ProblemStatus](#type-problemstatus)
    - [type Problem](#type-problem)
    - [type Testcase](#type-testcase)
    - [function getAllProblems](#function-getallproblems)
    - [function getAllProblemsMock](#function-getallproblemsmock)
    - [function getProblemContent](#function-getproblemcontent)
  - [マイページ](#マイページ)
    - [function getAllInvalidProblems](#function-getallinvalidproblems)
    - [function getAllInvalidProblemsMock](#function-getallinvalidproblemsmock)
    - [function getNextProblem](#function-getnextproblem)
    - [function getNextProblemMock](#function-getnextproblemmock)
- [uri 設計](#uri-設計)
  - [part 一覧ページ](#part-一覧ページ)
  - [unit 一覧ページ](#unit-一覧ページ)
  - [問題を解く画面](#問題を解く画面)

## part

### type Part

```typescript
export interface PartProps {
  id: number;
  partNumber: number;
  status: number; // 0〜100で進捗率を返す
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
export interface UnitProps {
  id: number;
  name: string;
  unitNumber: number;
  problemCount: number;
  status: number;
}
```

### function getAllUnits

```typescript
const getAllUnits = (partId: number): Unit[]
```

partId に属するユニットを全て返す。

### function getAllUnitsMock

```typescript
const getAllUnitsMock = (partId: number): Unit[]
```

### function getText

```typescript
const getText = (unitNumber: number): string
```

## Problem

### type ProblemStatus

```typescript
export type problemProps = {
  id: number;
  completed: boolean;
  invalid: boolean;
  submitted: boolean;
  part: number;
  unit: number;
  problemNumber: number;
};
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

### function getAllProblems

```typescript
const getAllProblems = (unitId: number): ProblemStatus[]
```

partId, unitId に属する問題を全て返す。

### function getAllProblemsMock

```typescript
const getAllProblemsMock = (unitId: number): ProblemStatus[]
```

### function getProblemContent

```typescript
const getProblemContent = (partNumber: number, unitNumber: number, problemNumber: number): Problem
```

partId, unitId, problemNumber に対応する問題のコンテンツを返す。

## マイページ

### function getAllInvalidProblems

```typescript
const getAllInvalidProblems = (userId: number): ProblemStatus[]
```

userId に属する invalid な問題を全て返す。

### function getAllInvalidProblemsMock

```typescript
const getAllInvalidProblemsMock = (userId: number): ProblemStatus[]
```

### function getNextProblem

```typescript
const getNextProblem = (userId: number): ProblemStatus
```

userId に属する次に解くべき問題を返す。

### function getNextProblemMock

```typescript
const getNextProblemMock = (userId: number): ProblemStatus
```

# uri 設計

## unit 一覧ページ

- /{partId}

## 問題 一覧ページ

- /{partId}/{unitId}/problems

## 解説文読むページ

- /{partId}/{unitId}/content

## 問題を解く画面

- /{partId}/{unitId}/problems/{problemNumber}
