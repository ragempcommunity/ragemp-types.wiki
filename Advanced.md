## Method to extend an object in a more advanced way

The new types offer some methods that will facilitate your development by auto-complete and also type-safe.

e.g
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
    <summary>See usage</summary>
    <img alt="So hidden image!" src="https://i.imgur.com/5BtP0t6.gif"/>
</details>