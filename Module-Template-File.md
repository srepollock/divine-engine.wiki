First please read the [CONTRIBUTING.md file](https://github.com/srepollock/divine-engine/blob/master/.github/CONTRIBUTING.md) before contributing to the project.

## Module Template
An example for class modules
```ts
/// Imports
export class BaseClass {
    // Variables
    public static s_publicStatic: string;
    ...
    private static s_privateStatic: string;
    ...
    public publicVariable: string;
    ...
    private privateVariable: string;
    ...
    // Getters/Setters
    public get variable(): string { return this.privateVariable; }
    public set variable(s: string) { this.privateVariable = s; }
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