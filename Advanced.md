## Events type-safe

The new types offer some methods that will facilitate your development by auto-complete and also type-safe.

```ts
// @types/index.d.ts
declare global {
    interface IServerEvents {
        playerLeaveHouse: (player: PlayerMp, houseId: number) => void;
    }
}

export {};
```
<details>
    <summary>See in action</summary>
    <img alt="See in action" src="https://i.imgur.com/5BtP0t6.gif"/>
</details>

## Cancelable events type-safe.

For cancelable events, we need to declare a handler as a function (does not work with arrow-function)

**WRONG!** ❌
```ts
mp.events.add('playerReady', (player) => {
    this.cancel = true; 
});
```

The above example will throw some errors.
> The containing arrow function captures the global value of 'this'.ts(7041)

> Element implicitly has an 'any' type because type 'typeof globalThis' has no index signature.ts(7017)

**GOOD!** 👍
```ts
mp.events.add('playerReady', function (player) {
    this.cancel = true; 
});
```
<details>
    <summary>See in action</summary>
    <img alt="See in action" src="https://i.imgur.com/BhYHNjf.gif"/>
</details>

## Class prototype type-safe

```ts
// @types/index.d.ts
declare global {
    interface PlayerMp {
        myMethod: () => void;
    }
}

export {};
```

<details>
    <summary>See in action</summary>
    <img alt="See in action" src="https://i.imgur.com/gWKtC6d.gif"/>
</details>