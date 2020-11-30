## 07 Directives Deep Dive

### 090 Module Introduction

Understanding Dierective

- Attribute Directives
- Structural Directives

### 091 ngFor and ngIf Recap

Trong 1 element không thể cùng sử dụng ngFor và ngIf

### 092 ngClass and ngStyle Recap

### 093 Creating a Basic Attribute Directive

Trong bài này chúng ta sẽ tạo một Directive đơn giản như sau:

app/basic-highlight/basic-highlight.directive.ts

```ts
import { Directive, ElementRef, OnInit } from '@angular/core';

@Directive({
  selector: '[appBasicHighlight]',
})
export class BasicHighlightDirective implements OnInit {
  constructor(private elementRef: ElementRef) {}

  ngOnInit() {
    this.elementRef.nativeElement.style.backgroundColor = 'green';
  }
}
```

Để sử dụng được Directive thì chúng ta cần import nó vào phần `declarations` trong `app.module.ts`.

Bây giờ chúng ta có thể sử dụng nó như sau:

app.component.html

```html
<p appBasicHighlight>Style me with basic directive!</p>
```

### 094 Using the Renderer to build a Better Attribute Directive

Trong bài này chúng ta sẽ tạo `Directive` bằng `Renderer`.

> Cách này hay hơn cách trước (ông Max nói :v)

```cmd
ng g d better-highlight/better-highlight
```

better-highlight.directive.ts

```ts
import { Directive, ElementRef, OnInit, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]',
})
export class BetterHighlightDirective implements OnInit {
  constructor(private elRef: ElementRef, private renderer: Renderer2) {}

  ngOnInit() {
    this.renderer.setStyle(
      this.elRef.nativeElement,
      'background-color',
      'blue'
    );
  }
}
```

### 095 More about the Renderer

In the last lecture, we used the Angular Renderer class to change the style of a HTML element. As explained in that lecture, you should use the Renderer for any DOM manipulations.

Of course, you can do more than simply change the styling of an element via setStyle(). Learn more about the available Renderer methods [here](https://angular.io/api/core/Renderer2).

### 096 Using HostListener to Listen to Host Events

Trong bài này chúng ta sử dụng HostListener để thay đổi background của thẻ p khi di chuột vào hoặc ra khỏi nó

```better-lighlight.directive.ts
import { Directive, ElementRef, HostListener, OnInit, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]'
})
export class BetterHighlightDirective implements OnInit {
  constructor(private elRef: ElementRef , private renderer: Renderer2) { }

  ngOnInit() {
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
  }

  @HostListener('mouseenter') mouseover(eventData: Event) {
    this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
  }

  @HostListener('mouseleave') mouseleave(eventData: Event) {
    this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'transparent');
  }
}
```

### 097 Using HostBinding to Bind to Host Properties

Trong bài này chúng ta sẽ sử dụng HostBinding thay cho Renderer

```ts
import {
  Directive,
  ElementRef,
  HostBinding,
  HostListener,
  OnInit,
  Renderer2,
} from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]',
})
export class BetterHighlightDirective implements OnInit {
  @HostBinding('style.backgroundColor') backgroundColor: string = 'transparent';

  constructor(private elRef: ElementRef, private renderer: Renderer2) {}

  ngOnInit() {
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
  }

  @HostListener('mouseenter') mouseover(eventData: Event) {
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
    this.backgroundColor = 'blue';
  }

  @HostListener('mouseleave') mouseleave(eventData: Event) {
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'transparent');
    this.backgroundColor = 'transparent';
  }
}
```

Đây là cách tốt nhất để làm việc với `Element` bên trong `Directive`

### 098 Binding to Directive Properties

Trong bài này chúng ta sẽ chỉnh sửa Directive để nó có thể nhận giá trị động

```ts
import {
  Directive,
  ElementRef,
  HostBinding,
  HostListener,
  Input,
  OnInit,
  Renderer2,
} from '@angular/core';

@Directive({
  selector: '[appBetterHighlight]',
})
export class BetterHighlightDirective implements OnInit {
  @Input() defaultColor: string = 'transparent';
  @Input() highlightColor: string = 'blue';
  @HostBinding('style.backgroundColor') backgroundColor: string;

  constructor(private elRef: ElementRef, private renderer: Renderer2) {}

  ngOnInit() {
    this.backgroundColor = this.defaultColor;
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
  }

  @HostListener('mouseenter') mouseover(eventData: Event) {
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'blue');
    this.backgroundColor = this.highlightColor;
  }

  @HostListener('mouseleave') mouseleave(eventData: Event) {
    // this.renderer.setStyle(this.elRef.nativeElement, 'background-color', 'transparent');
    this.backgroundColor = this.defaultColor;
  }
}
```

app.component.html

```html
<p appBetterHighlight [defaultColor]="'yellow'" [highlightColor]="'red'">
  Style me with basic directive!
</p>
```

Chúng ta có thể đặt Alias cho Input cùng tên với directive và cập nhật lại như sau:

```ts
@Input('appBetterHighlight') highlightColor: string = 'blue';
```

```html
<p [appBetterHighlight]="'red'" defaultColor="yellow">
  Style me with basic directive!
</p>
```

### 099 What Happens behind the Scenes on Structural Directives

Nếu chúng ta thay `*ngIf` thành `[ngIf]` thì nó vẫn hoạt động bình thường

### 100 Building a Structural Directive

Chúng ta có thể tạo ra một `Structural Directive` tương tự như `ngIf` và `ngFor` như sau:

```ts
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appUnless]',
})
export class UnlessDirective {
  @Input() set appUnless(condition: boolean) {
    if (!condition) {
      this.vcRef.createEmbeddedView(this.templateRef);
    } else {
      this.vcRef.clear();
    }
  }

  constructor(
    private templateRef: TemplateRef<any>,
    private vcRef: ViewContainerRef
  ) {}
}
```

```html
<div *appUnless="onlyOdd">
  <li
    class="list-group-item"
    *ngFor="let even of evenNumbers"
    [ngClass]="{odd: even % 2 !== 0}"
    [ngStyle]="{backgroundColor: even % 2 != 0 ? 'yellow' : 'transparent'}"
  >
    {{ even }}
  </li>
</div>
```

### 101 Understanding ngSwitch

Chúng ta có thể sử dụng ngSwitch theo template sau:

```html
<div [ngSwitch]="conditionExpression">
  <div *ngSwitchCase="expression">output</div>
  <div *ngSwitchDefault>output2</div>
</div>
```
