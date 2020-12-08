### 115 Introduction

Trong phần này chúng ta sẽ sử dụng Services vào dự án

### 116 Setting up the Services

Chúng ta sẽ tạo 2 services sau:

1. recipes/recipe.service.ts
2. shopping-list/shopping-list.service.ts

### 117 Managing Recipes in a Recipe Service

Chúng ta sẽ tạo RecipeService để lưu và trả về danh sách recipes như sau:

recipe.service.ts

```ts
import { Recipe } from './recipe.model';

export class RecipeService {
  private recipes: Recipe[] = [
    new Recipe(
      'Recipe Test 1',
      'This is simple a test 1',
      'https://i1.wp.com/www.eatthis.com/wp-content/uploads/2019/10/pumpkin-pad-thai-recipe.jpg'
    ),
    new Recipe(
      'Recipe Test 2',
      'This is simple a test 2',
      'https://food.fnr.sndimg.com/content/dam/images/food/fullset/2018/9/26/0/FNK_Tuscan-Chicken-Skillet_H2_s4x3.jpg.rend.hgtvcom.826.620.suffix/1537973085542.jpeg'
    ),
  ];

  getRecipes(): Recipe[] {
    return this.recipes.slice();
  }
}
```

Sau đó thêm vào `provides` trong `RecipeComponent` để có thể sử dụng trong `RecipeComponent` và các `Child Components` của nó

### 118 Using a Service for Cross-Component Communication

Trong bài này chúng ta sử dụng RecipeService để thay cho cách làm ở bài 087

1. Thêm `EventEmitter` vào `recipe.service.ts`

```ts
recipeSelected = new EventEmitter<Recipe>();
```

2. `Emit` trong `recipe-item.component.ts`

```ts
onSelected(): void {
  this.recipeService.recipeSelected.emit(this.recipe);
}
```

3. `Subscribe` trong `recipes.component.ts`

```ts
ngOnInit(): void {
  this.recipeService.recipeSelected.subscribe(
    (recipe: Recipe) => {
      this.recipeSelected = recipe;
    }
  );
}
```

### 119 Adding the Shopping List Service

Chúng ta tạo `ShoppingListService` như sau:

`shopping-list.service.ts`

```ts
import { Ingredient } from '../shared/ingredient.model';

export class ShoppingListService {
  private ingredients: Ingredient[] = [
    new Ingredient('Apples', 5),
    new Ingredient('Tomatoes', 10),
  ];

  getIngredients() {
    return this.ingredients.slice();
  }

  addIngredient(ingredient: Ingredient) {
    this.ingredients.push(ingredient);
  }
}
```

### 120 Using Services for Pushing Data from A to B

Khi chạy thử, chúng ta thấy khi thêm một Ingredient, ứng dụng không hiển thị lỗi nhưng new ingredient cũng không hiển thị trong danh sách. Lý do là bởi vì chúng ta chỉ lấy một bản copy từ ShoppingListService. Để sửa lỗi này chúng ta chỉ đơn giản là đổi `return this.ingredients.slice();` thành `return this.ingredients;` là được.

Tuy nhiên trong bày này chúng ta sử dụng một cách khác đó là dùng EventEmitter để emit và subscribe khi có thay đổi.

### 121 Adding Ingredients to Recipes

Trong 1 Recipe sẽ có nhiều Ingredient cho nên chúng ta sẽ thêm Ingredient vào Recipe như sau:

1. Cập nhật `recipe.model.ts`

```ts
import { Ingredient } from '../shared/ingredient.model';

export class Recipe {
  public name: string;
  public description: string;
  public imagePath: string;
  public ingredients: Ingredient[];

  constructor(
    name: string,
    desc: string,
    imagePath: string,
    ingredients: Ingredient[]
  ) {
    this.name = name;
    this.description = desc;
    this.imagePath = imagePath;
    this.ingredients = ingredients;
  }
}
```

2. Cập nhật `recipe.service.ts`

```ts
private recipes: Recipe[] = [
  new Recipe(
    'Recipe Test 1',
    'This is simple a test 1',
    'https://i1.wp.com/www.eatthis.com/wp-content/uploads/2019/10/pumpkin-pad-thai-recipe.jpg',
    [new Ingredient('Meat', 1), new Ingredient('French Fries', 20)]
  ),
  new Recipe(
    'Recipe Test 2',
    'This is simple a test 2',
    'https://food.fnr.sndimg.com/content/dam/images/food/fullset/2018/9/26/0/FNK_Tuscan-Chicken-Skillet_H2_s4x3.jpg.rend.hgtvcom.826.620.suffix/1537973085542.jpeg',
    [new Ingredient('Buns', 2), new Ingredient('Meat', 1)]
  ),
];
```

3. Hiển thị Ingredients trong recipe-detail.component.html

```html
<ul class="list-group">
  <li class="list-group-item" *ngFor="let ingredient of recipe.ingredients">
    <p>{{ ingredient.name }} - {{ ingredient.amount }}</p>
  </li>
</ul>
```

### 122 Passing Ingredients from Recipes to the Shopping List

Trong bài này chúng ta thực hiện hành động `Manage Recipe` > `To Shopping List` để thêm danh sách `Ingredients` của một `Recipe` vào `Shopping List`

