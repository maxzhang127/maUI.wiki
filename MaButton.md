# MaButton

按钮控件

## 接口和默认值

```
class ButtonOption implements IOption {
    [key: string]: string | boolean | null;

    public color: "primary" | "secondary" | "success" | "warning" | "danger";
    public disable: boolean | null;
    public size: "small" | "medium" | "large";

    public constructor() {
        this.color = "primary";
        this.disable = false;
        this.size = "medium";
    }
}
```