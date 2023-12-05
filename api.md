# api 設計書

## part

### type Part

```typescript
export interface Part {
	id: string;
	name: string;
	status: number;
}
```

### function getAllParts

```typescript
const getAllParts = (userId: number): []Part
```


パートを全て返す。
