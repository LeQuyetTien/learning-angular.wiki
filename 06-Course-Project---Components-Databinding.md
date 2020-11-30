## 06 Course Project - Components Databinding

### 084 Introduction

### 085 Adding Navigation with Event Binding

Bài này sử dụng `@Output` để nội dung của `AppComponent` chỉ hiển thị `Recipe` hoặc `Shopping List` khi chúng ta click từ `HeaderComponent`

### 086 Passing Recipe Data with Property Binding

Bài này sử dụng `@Input` để hiển thị mảng `recipes` từ `RecipeListComponent` sang `RecipeItemComponent`

### 087 Passing Data with Event and Property Binding

Bài này chúng ta sử dụng kết hợp `@Input` và `@Output` để hiển thị một `Recipe` vào `RecipeDetailComponent` khi `click` vào một `Recipe` từ `RecipeItemComponent`.

Cách làm thì hơi lằng ngoằng tí, nhưng mà nó làm việc! Cụ thể, khi `click` vào một `Recipe` trong `RecipeItemComponent`, chúng ta sẽ `@Output` sang `RecipeListComponent`, rồi sau đó lại `@Output` sang `RecipeComponent`, tại đây ta có `data` của `Recipe` được chọn, rồi `@Input` vào `RecipeDetailComponent` để hiển thị ra.

Trong bày này còn sử dụng `@ngIf` và `ng-template` để hiện thị message khi chưa có `Recipe` nào được chọn

### 088 Make sure you have FormsModule added

Nếu sử dụng form thì phải thêm FormsModule vào AppModule

### 089 Allowing the User to Add Ingredients to the Shopping List

Bài này chúng ta sử dụng `@Output` `EventEmitter` để thêm `Igradient` từ `ShoppingEditComponent` và hiển thị ra `ShoppingListComponent`
