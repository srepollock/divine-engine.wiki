First please read the [CONTRIBUTING.md file](https://github.com/srepollock/divine-engine/blob/master/.github/CONTRIBUTING.md) before contributing to the project.

# Module Template
An example for class modules
```ts
/// Imports
export class BaseClass {
    // Variables
    public static publicStatic: string;
    ...
    private static _privateStatic: string;
    ...
    public publicVariable: string;
    ...
    private _privateVariable: string;
    ...
    // Getters/Setters
    public get variable(): string { return this._privateVariable; }
    public set variable(s: string) { this._privateVariable = s; }
    ...
    // Methods
    constructor() {}
    public static publicStaticMethod(): void {}
    ...
    private static privateStaticMethod(): void {}
    ...
    public publicMethod(): void {}
    ...
    private privateMethod(): void {}
    ...
}
```