# front api 設計書

mockは@/mock/indexから全てimportできる。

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
		- [getAllProblems](#getallproblems)
		- [getAllProblemsMock](#getallproblemsmock)
		- [function getProblem](#function-getproblem)

## part

### type Part

```typescript
interface Part {
  id: number;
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
  id: number;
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

### type ProblemStatus

```typescript
interface ProblemStatus {
  id: number;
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

### getAllProblems

```typescript
const getAllProblems = (userId: number, partId: number, unitId: number): ProblemStatus[]
```

partId, unitId に属する問題を全て返す。

### getAllProblemsMock

```typescript
const getAllProblemsMock = (userId: number, partId: number, unitId: number): ProblemStatus[]
```

### function getProblem

```typescript
const getProblem = (partId: number, unitId: number, problemNumber: number): Problem
```

partId, unitId, problemNumber に対応する問題のコンテンツを返す。
