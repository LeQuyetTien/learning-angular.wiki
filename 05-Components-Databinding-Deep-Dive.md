## 05 Components Databinding Deep Dive

### 063 Module Introduction

Understanding Components & Databinding

### 064 Splitting Apps into Components

Tách code từ AppComponent to CockpitComponent và ServerElementComponent

### 065 Property Event Binding Overview

### 066 Binding to Custom Properties

Trong bài này chúng ta học được cách sử dụng Input

Trong file `AppComponent` chúng ta có 1 mảng `serverElements`

```ts
serverElements = [
  { type: 'server', name: 'Testserver', content: 'Just a test!' },
];
```

Trong app-component chúng ta sử dụng ngFor để duyệt qua từng phần tử của mảng `serverElements` và đưa đưa vào `app-server-element`

Vấn đề bây giờ là làm sao từ app.component.html chúng ta truyền được từng giá trị của mảng `serverElements` qua ServerElementComponent để hiển thị? Câu trả lời là sử dụng `@Input`

Trong ServerElementComponent chúng ta sẽ khai báo một `Input` tên là `element` như sau:

```ts
@Input() element: { type: string, name: string, content: string };
```

Nhớ import `Input` từ `@angular/core`. Mục đích câu lệnh trên là để khai báo răng element là 1 object có 3 giá trị là `type, name, string` và nó là sẽ nhận giá trị từ bên ngoài thông qua selector `app-server-element`

Trong app.component.html chúng ta sẽ thêm vào thuộc tính element cho thẻ `app-server-element` như sau:

```html
<app-server-element
  *ngFor="let serverElement of serverElements"
  [element]="serverElement"
></app-server-element>
```

### 067 Asigning an Alias to Custom Properties

Thay vì sử dụng tên biến `element` từ `ServerElementComponent` như là tên của thuộc tính trong thẻ `app-server-element`. Chúng ta có thể sử dụng Alias để thay đổi tên của thuộc tính như sau:

Thay đổi `@Input()` thành` @Input('srvElement')`

Trong app.component.html, thuộc tính element bây giờ sẽ được đổi thành srvElement

```html
<app-server-element
  *ngFor="let serverElement of serverElements"
  [srvElement]="serverElement"
></app-server-element>
```

### 068 Binding to Custom Events

Bài trước chúng ta đã học cách sử dụng `Input`, bài này chúng ta sẽ học về `Output`

Mục tiêu là chúng ta sẽ tạo một `Custom Event`. Vậy `Custom Event` là cái gì? Những cái như (click), (onChange), ... được gọi là `event`. Vậy `Custom Event` là `event` mà do chúng ta tự tạo ra ví dụ như `(serverCreated)`, (`blueprintCreated)`

À, đã hiểu. Vậy làm sao để tạo `Custom Event`?

Trong bài này, chúng ta sẽ sử dụng Custom Event để truyền data khi click vào button từ CockpitComponent sang AppComponent

Trong `app.component.html` chúng ta sẽ thêm 2 Custom Event là `(serverCreated)`, (`blueprintCreated)` vào thẻ `app-cockpit` để thực hiện 2 funtion là `onServerAdded($event)` và `onBlueprintAdded($event)` với $event là data từ CockpitComponent truyền sang có kiểu dữ liệu là một object có 2 giá trị như sau: `{ serverName: string; serverContent: string }`.

```html
<app-cockpit
  (serverCreated)="onServerAdded($event)"
  (blueprintCreated)="onBlueprintAdded($event)"
></app-cockpit>
```

Tiếp theo chúng ta sẽ định nghĩa 2 `Custom Event` trong CockpitComponent như sau:

```ts
@Output() serverCreated = new EventEmitter<{ serverName: string; serverContent: string; }>();
@Output() blueprintCreated = new EventEmitter<{ serverName: string; serverContent: string; }>();
```

Sử dụng @Output để có thể sử dụng Custom Event từ bên ngoài

> Nhớ import Output và EventEmitter từ @angular/core

Trong file `cockpit.component.html` chúng ta sẽ có 2 button với 2 function là `onAddServer()` và `onAddBlueprint()`

```html
<div class="col-xs-12">
  <p>Add new Servers or blueprints!</p>
  <label>Server Name</label>
  <input type="text" class="form-control" [(ngModel)]="newServerName" />
  <label>Server Content</label>
  <input type="text" class="form-control" [(ngModel)]="newServerContent" />
  <br />
  <button class="btn btn-primary" (click)="onAddServer()">Add Server</button>
  <button class="btn btn-primary" (click)="onAddBlueprint()">
    Add Server Blueprint
  </button>
</div>
```

Trong `cockpit.component.ts` chúng ta sẽ định nghĩa như sau:

```ts
onAddServer() {
    this.serverCreated.emit({
      serverName: this.newServerName,
      serverContent: this.newServerContent,
    });
  }

  onAddBlueprint() {
    this.blueprintCreated.emit({
      serverName: this.newServerName,
      serverContent: this.newServerContent,
    });
  }
```

Chúng ta Sử dụng `this.serverCreated.emit()` và `this.blueprintCreated.emit()` để truyền data sang AppComponent

### 069 Asigning an Alias to Custom Events

Tương tự hàm `Input`, với hàm `Output` chúng ta cũng có thể sử dụng Alias như sau:

app.component.html

```html
<app-cockpit
  (serverCreated)="onServerAdded($event)"
  (bpCreated)="onBlueprintAdded($event)"
></app-cockpit>
```

cockpit.component.ts

```ts
@Output('bpCreated')blueprintCreated = new EventEmitter<{ serverName: string; serverContent: string; }>();
```

### 070 Custom Property and Event Binding Summary

Cách tiếp cận sử dụng @Input and @Output chỉ phù hợp trong trường hợp chỉ có 1 parent component và 1 child component giao tiếp với nhau. Trong một số trường hợp khác thì nó không phù hợp, chúng ta sẽ có một cách tiếp cận khác sẽ học trong bài sau.

### 071 Understanding View Encapsulation

Khi chạy thử ứng dụng, chúng ta thấy rằng khi tạo Server Blueprint thì giá trị của nó không được chuyển sang màu xanh. Mặc dù Trong app.component.css chúng ta đã định nghĩa `p { color: blue; }`.

Khi inspect ra thì chúng ta sẽ thấy trong các thẻ chúng ta sử dụng trong các component sẽ có thêm các thuộc tính như `_ngcontent-poy-c42`. Đây là những giá trị mà Angular tạo ra để phân tách style cho từng component.

Bây giờ, để đổi màu của Server Bluesprint thì chúng ta cần phải thêm đoạn code vào trong component sử dụng nó là server-element.component.css như sau:

```css
p {
  color: blue;
}
```

### 072 More on View Encapsulation

Bình thường file `CSS` bên trong một component chỉ được áp dụng cho component đó.

Tuy nhiên khi thêm thuộc tính `encapsulation` vào `Component` thì những style trong component sẽ được áp dụng `Global`

```ts
@Component({
  selector: 'app-server-element',
  templateUrl: './server-element.component.html',
  styleUrls: ['./server-element.component.css'],
  encapsulation: ViewEncapsulation.None
})
```

`server-element.component.css`

```css
label {
  color: red;
}
```

Sau khi chúng ta thêm style trên vào thì tất cả thẻ label trong ứng dụng đều chuyển sang màu đỏ

### 073 Using Local References in Templates

Thay vì sử dụng ngModel cho biến newSererName, chúng ta có thể sử dụng Local References như sau:

```html
<!-- <input type="text" class="form-control" [(ngModel)]="newServerName"> -->
<input type="text" class="form-control" #serverNameInput />
<label>Server Content</label>

<!-- <button class="btn btn-primary" (click)="onAddServer()">Add Server</button> -->
<button class="btn btn-primary" (click)="onAddServer(serverNameInput)">
  Add Server
</button>
```

> Lưu ý: Local References chỉ có thể sử dụng trong file HTML

Chúng ta sẽ cập nhật lại file `cockpit.component.ts` như sau:

```ts
// newServerName = '';
newServerContent = '';

constructor() {}

ngOnInit(): void {}

onAddServer(nameInput: HTMLInputElement) {
  this.serverCreated.emit({
    serverName: nameInput.value,
    serverContent: this.newServerContent,
  });
}

onAddBlueprint(nameInput: HTMLInputElement) {
  this.blueprintCreated.emit({
    serverName: nameInput.value,
    serverContent: this.newServerContent,
  });
}
```

### 074 ViewChild() in Angular 8

Trong Angular 8+, cú pháp `@ViewChild()` bị thay đổi như sau:

Thay:

```ts
@ViewChild('serverContentInput') serverContentInput: ElementRef;
```

bằng

```ts
@ViewChild('serverContentInput', {static: true}) serverContentInput: ElementRef;
```

Sử dụng `{ static: true }` nếu bạn cần truy cập trong ngOnInit(). Nếu không thì sử dụng `false`.

Nếu bạn sử dụng Angular 9, bạn chỉ cần thêm { static: true } (if needed) chứ không cần thêm { static: false }.

### 075 Getting Access to the Template DOM with ViewChild

Trong bài này chúng ta sẽ học về `@ViewChild`

Chúng ta sử dụng Local Reference trong HTML và add ViewChild trong TS như sau:

cockpit.component.html

```html
<!-- <input type="text" class="form-control" [(ngModel)]="newServerContent"> -->
<input type="text" class="form-control" #serverContentInput />
```

cockpit.component.ts

```ts
@ViewChild('serverContentInput') serverContentInput: ElementRef;

constructor() {}

ngOnInit(): void {}

onAddServer(nameInput: HTMLInputElement) {
  this.serverCreated.emit({
    serverName: nameInput.value,
    serverContent: this.serverContentInput.nativeElement.value,
  });
}

onAddBlueprint(nameInput: HTMLInputElement) {
  this.blueprintCreated.emit({
    serverName: nameInput.value,
    serverContent: this.serverContentInput.nativeElement.value,
  });
}
```

### 076 Projecting Content into Components with ng-content

Mặc định, nội dung bên trong thẻ đóng và thẻ mở của một component sẽ không được áp dụng, Angular không quan tâm đến chúng. Nhưng chúng ta có thể thay đổi nó bằng cách sử dụng `<ng-content></ng-content>` trong template của component như sau:

app.component.html

```html
<app-server-element
  *ngFor="let serverElement of serverElements"
  [srvElement]="serverElement"
>
  <p>
    <strong *ngIf="serverElement.type === 'server'" style="color: red"
      >{{ serverElement.content }}</strong
    >
    <em *ngIf="serverElement.type === 'blueprint'"
      >{{ serverElement.content }}</em
    >
  </p>
</app-server-element>
```

server-element.component.html

```html
<div class="panel panel-default">
  <div class="panel-heading">{{ element.name }}</div>
  <div class="panel-body">
    <ng-content></ng-content>
  </div>
</div>
```

### 077 Understanding the Component Lifecycle

Khi chúng ta tạo component bằng CLI, chúng ta sẽ thấy hàm `ngOnInit` bên trong file TS của component. Vậy nó dùng để làm gì?

- ngOnChanges: được gọi ngay khi một component được tạo hay giá trị của @Input thay đổi
- ngOnInit: được gọi một khi component khởi tạo, sau `constructor`
- ngDoCheck: được gọi khi có sự thay đổi như khi nhập input, click button, ...
- ngAfterContentInit: được gọi sau khi content (ng-content) được gắn vào view
- ngAfterContentChecked: được gọi khi nội dung ng-content có thay đổi
- ngAfterViewInit: được gọi khi tất cả thành phần đã được render
- ngAfterViewChecked: được gọi khi có sự thay đổi sau khi tất cả thành phần đã được render

### 078 Seeing Lifecycle Hooks in Action

Để sử dụng ngOnChanges, chúng ta cần import từ @angular/core và thêm vào implements của Component class như sau:

```ts
import {
  Component,
  Input,
  OnChanges,
  OnInit,
  SimpleChanges,
  ViewEncapsulation,
} from '@angular/core';

export class ServerElementComponent implements OnInit, OnChanges {
  ngOnChanges(changes: SimpleChanges): void {
    console.log('OnChanges called');
  }
}
```

`ngOnChanges` được gọi sau `constructor` và trước `ngOnInit`

Khi chúng ta tạo mới một giá trị thì cả `constructor`, `ngOnInit` và `ngOnChanges` đều được gọi. Nhưng khi chúng ta thay đổi giá trị thì chỉ `ngOnChanges` được gọi.

`ngDoCheck` được gọi sau `ngOnInit`, khi có bất kỳ thay đổi nào trên component

`ngAfterContentInit` được gọi sau `ngDoCheck`, và chỉ chạy 1 lần

`ngAfterContentChecked` được gọi ngay sau mỗi `ngDoCheck`

`ngAfterViewInit` và `ngAfterViewChecked` tương tự cũng như chạy sau `ngAfterContentInit` và `ngAfterContentChecked`

`ngOnDestroy` được gọi khi một component bị destroy

### 079 Lifecycle Hooks and Template Access

Bây giờ chúng ta thử tạo một ViewChild và console.log nó ra bên trong `ngOnInit` và `ngAfterViewInit` như sau:

```ts
@ViewChild('heading') header: ElementRef;

ngOnInit(): void {
  console.log('ngOnInit called');
  console.log(this.header.nativeElement.textContent);
}

ngAfterViewInit() {
  console.log('ngAfterViewInit called');
  console.log(this.header.nativeElement.textContent);
}
```

Kết quả console.log trong `ngOnInit` sẽ bị lỗi vì `this.header.nativeElement` is undefined, còn trong ngAfterViewInit sẽ có giá trị.

### 080 ContentChild() in Angular 8

### 081 Getting Access to ng-content With ContentChild

Trong bài này chúng ta sẽ học cách sử dụng `@ContentChild` để lấy giá trị của một `Local Reference` là `#contentParagraph` từ `ng-content` trong `app.component.html`

app.component.html

```html
<app-server-element
  *ngFor="let serverElement of serverElements"
  [srvElement]="serverElement"
  [name]="serverElement.name"
>
  <p #contentParagraph>
    <strong *ngIf="serverElement.type === 'server'" style="color: red"
      >{{ serverElement.content }}</strong
    >
    <em *ngIf="serverElement.type === 'blueprint'"
      >{{ serverElement.content }}</em
    >
  </p>
</app-server-element>
```

server-element.component.ts

```ts
@ContentChild('contentParagraph') paragraph: ElementRef;
```

### 082 Wrap Up

### 083 [OPTIONAL] Assignment Solution
