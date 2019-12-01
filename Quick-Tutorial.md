# Writing code of your Custom FlexBalancer Answer.
## From simple to complicated.

First of all - let's take a look at our 'main' asynchronous function `onRequest`. It has two params: `req` (Request) and `res` Response). 

* **req** (Request) - provides you with all available information regarding requesting user.
* **res** (Response) - helps you to form specific answer.

## Check if user ip is at specific range.

First of all let's create the simpliest answer. It will check user ip and if it is at specific range - return `answer.formyiprange.net` with TTL 10. If it does not - return `answer.otherranges.net` with TTL 15.

We have user IP at our IRequest interface

```typescript
    readonly ip: TIp;
    ...
    city?: number;
    country?: TCountry;
    state?: TState | null;
    continent?: TContinent;
    latitude?: number;
    longitude?: number;
```    