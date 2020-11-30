## 03 Course Project - The Basics

Trong phần này chúng ta sẽ tạo một project shopping list để thực hành những cái đã học được.

### 043 Project Introduction

### 044 Planning the App

![Planling the App](https://i.ibb.co/tsnwr3b/vlcsnap-2020-11-26-07h32m56s412.png)

### 045 Installing Bootstrap Correctly

In the next lecture, we set up the course project. For that, we'll install the Bootstrap CSS Framework.

In this course, we use version 3 of the framework, install it via `npm install --save bootstrap@3` => The `@3` is important!

Additionally, when using a project created with Angular CLI 6+ (check via `ng -v`), you'll have an `angular.json` file instead of an .`angular-cli.json` file. In that file, you still need to add Bootstrap to the styles[] array as shown in the next video, but the path should be `node_modules/bootstrap/dist/css/bootstrap.min.css` , NOT `../node_modules/bootstrap/dist/css/bootstrap.min.css`. The leading `../` must not be included.

Also see this lecture - I do show the complete setup process there: https://www.udemy.com/the-complete-guide-to-angular-2/learn/v4/t/lecture/6655614/

### 046 Setting up the Application

Khôi phục lại dự án để bắt đầu dự án mới. Thay vì phải tạo mới dự án và cài đặt Bootstrap lại.

### 047 Creating the Components

Tạo HeaderComponent bằng tay.
Tạo RecipesComponent bằng CLI:

```cmd
ng g c recipes --skipTests true
```

> Thêm `--skipTest true` nếu không cần file test .spec.ts

> Component không nhất thiết phải nằm ở thư mục `app`

Chúng ta sẽ tạo `RecipeDetailComponent` trong thư mục `recipes` như sau:

```cmd
ng g c recipes/recipe-detail --skipTests true
```

Tương tự, chúng ta sẽ tạo các component sau:

recipe/recipe-list
recipe/recipe-detail
recipe/recipe-detail/recipe-item
shopping-list
shopping-list/shopping-edit

### 048 Using the Components

### 049 Adding a Navigation Bar

### 050 Alternative Non-Collapsable Navigation Bar

### 051 Creating a Recipe Model

Chúng ta sẽ tạo một `Recipe` Model là một `class` trong `OOP` với các thuộc tính và gán giá trị trong hàm `constructor`

```ts
export class Recipe {
  public name: string;
  public description: string;
  public imagePath: string;

  constructor(name: string, desc: string, imagePath: string) {
    this.name = name;
    this.description = desc;
    this.imagePath = imagePath;
  }
}
```

### 052 Adding Content to the Recipes Components

### 053 Outputting a List of Recipes with ngFor

```html
<div class="row">
  <div class="col-xs-12">
    <a href="#" class="list-group-item clearfix" *ngFor="let recipe of recipes">
      <div class="pull-left">
        <h4 class="list-group-item-heading">{{ recipe.name }}</h4>
        <p class="list-group-item-text">{{ recipe.description }}</p>
      </div>
      <span class="pull-right">
        <img
          [src]="recipe.imagePath"
          alt=""
          class="img-responsive"
          style="max-height: 50px;"
        />
      </span>
    </a>
    <app-recipe-item></app-recipe-item>
  </div>
</div>
```

### 054 Displaying Recipe Details

### 055 Working on the ShoppingListComponent

### 056 Creating an Ingredient Model

```ts
export class Ingredient {
  public name: string;
  public amount: number;

  constructor(name: string, amount: number) {
    this.name = name;
    this.amount = amount;
  }
}
```

Viết gọn lại như sau:

```ts
export class Ingredient {
  constructor(public name: string, public amount: number) {}
}
```

### 057 Creating and Outputting the Shopping List

### 058 Adding a Shopping List Edit Section

### 059 Wrap Up Next Steps
