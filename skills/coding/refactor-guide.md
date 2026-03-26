# Refactor Guide

> Get a clear, step-by-step refactoring plan for messy or overly complex code.

## Category

`coding`

## Prompt

```
Please help me refactor the following {{LANGUAGE}} code. My goals are:
{{GOALS}}

Current code:
{{CODE}}

Please provide:
1. A brief diagnosis of the main issues.
2. A numbered, step-by-step refactoring plan (each step should be independently testable).
3. The refactored code.
4. A note on any trade-offs introduced by the refactoring.
```

## Example

**Input:**
```
Language: TypeScript
Goals: Improve readability, reduce duplication
Code:
function processOrder(order: any) {
  if (order.type === 'digital') {
    console.log('Sending download link to ' + order.email);
    order.status = 'completed';
  } else if (order.type === 'physical') {
    console.log('Shipping to ' + order.address);
    order.status = 'shipped';
  }
  db.save(order);
}
```

**Output:**
```
Diagnosis: The function mixes fulfilment logic with persistence, uses `any`
typing, and will grow unwieldy as order types increase.

Refactoring plan:
1. Add an Order type interface.
2. Extract fulfilment into a strategy map keyed by order type.
3. Separate the DB save call from the fulfilment logic.

Refactored code:
interface Order { type: 'digital' | 'physical'; email?: string; address?: string; status: string; }
const fulfil: Record<Order['type'], (o: Order) => void> = {
  digital:  o => { console.log(`Sending download link to ${o.email}`);  o.status = 'completed'; },
  physical: o => { console.log(`Shipping to ${o.address}`);             o.status = 'shipped';   },
};
function processOrder(order: Order): void {
  fulfil[order.type](order);
  db.save(order);
}

Trade-offs: Adding new order types is now a one-liner, but the strategy map
requires all type keys to be handled at compile time.
```

## Tips

- Specify your goals clearly (readability, performance, testability, etc.).
- Ask for one step at a time if the codebase is large.

## Tags

`refactoring`, `clean-code`, `architecture`
