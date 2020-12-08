### 123 Module Introduction

Trong phần này chúng ta sẽ học về Routing

### 124 Why do we need a Router

Chúng ta sử dụng `Router` để `Module` hóa ứng dụng, chỉ load những trang cần thiết chứ không phải load tất cả vào `AppComponent`

### 125 Understanding the Example Project

Trong ứng dụng, chúng ta có 3 phần chính:

1. Home

2. Servers

- View and Edit Servers

- A Service is used to load and update Servers

3. Users

- View Users

Chúng ta sẽ cải thiện ứng dụng bằng cách sử dụng `Routing`.

### 126 Setting up and Loading Routers

Đầu tiên, để sử dụng `Routers` chúng ta cần khai báo và import vào `AppModule` như sau:

`app.module.ts`

```ts
import { RouterModule, Routes } from '@angular/router';
...
const appRoutes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', component: UserComponent },
  { path: 'servers', component: ServersComponent },
];
...
imports: [
    ...
    RouterModule.forRoot(appRoutes)
  ],
```

Sau đó thêm thẻ `<router-outlet></router-outlet>` vào `app.component.html`

### 127 Navigating with Router Links

Để điều hướng, đơn giản chúng chỉ cần sửa link `href` lại như sau:

```html
<ul class="nav nav-tabs">
  <li role="presentation" class="active"><a href="/">Home</a></li>
  <li role="presentation"><a href="/servers">Servers</a></li>
  <li role="presentation"><a href="/users">Users</a></li>
</ul>
```

Tuy nhiên đây không phải là cách điều hướng trong ứng dụng Angular. Nếu chúng ta điều hướng kiểu này, thì toàn bộ trang web sẽ được tải lại.

Chúng ta sẽ sử dụng `routerLink` như sau:

```html
<ul class="nav nav-tabs">
  <li role="presentation" class="active"><a routerLink="/">Home</a></li>
  <li role="presentation"><a routerLink="/servers">Servers</a></li>
  <li role="presentation"><a [routerLink]="['/users']">Users</a></li>
</ul>
```

Khi chúng ta `click` vào `routerLink`, `Angular` sẽ tìm đến `Component` tương ứng với `link` đó rồi `import` nội dung vào thẻ `<router-outlet></router-outlet>`

### 128 Understanding Navigation Paths

Điều hướng trong trong Angular cũng tương tự như điều hướng thư mục thôi.

Ví dụ như chúng ta đang ở `localhost:4200/servers`:

- `routerLink="servers"` <=> `localhost:4200/servers/servers`
- `routerLink="./something"` <=> `localhost:4200/servers/something`
- `routerLink="../users"` <=> `localhost:4200/users`
- `routerLink="/"` <=> `localhost:4200`

### 129 Styling Active Router Links

Trong Boostrap, để highlight tab đang active, chúng ta thêm class="active" vào tab đó. Để thêm class cho router đang active chúng ta sử dụng `routerLinkActive` như sau:

```html
<ul class="nav nav-tabs">
  <li role="presentation" routerLinkActive="active">
    <a routerLink="/">Home</a>
  </li>
  <li role="presentation" routerLinkActive="active">
    <a routerLink="/servers">Servers</a>
  </li>
  <li role="presentation" routerLinkActive="active">
    <a [routerLink]="['/users']">Users</a>
  </li>
</ul>
```

Tuy nhiên có 1 vấn đề, tab Home luôn được active, bởi vì path đến Home Page là `"/"`, mà trong path của Users Page và Servers Page cũng có chứa `"/"`. Để sửa vấn đề này, chúng ta sử dụng `routerLinkActiveOptions` như sau:

```html
<ul class="nav nav-tabs">
  <li
    role="presentation"
    routerLinkActive="active"
    [routerLinkActiveOptions]="{exact: true}"
  >
    <a routerLink="/">Home</a>
  </li>
</ul>
```

### 130 Navigating Programmatically

Để điều hướng trong TS chúng ta làm như sau:

```ts
import { Router } from '@angular/router';
...
export class HomeComponent implements OnInit {

  constructor(private router: Router) { }

  onLoadServer() {
    this.router.navigate(['/servers']);
  }
}
```

### 131 Using Relative Paths in Programmatic Navigation

Ok, bây giờ chúng ta thử điều hướng đến `/servers` trong `ServersComponent`

servers.component.html

```html
<button class="btn btn-primary" (click)="onReload()">Reload Page</button>
```

servers.component.ts

```ts
onReload() {
  this.router.navigate(['/servers']);
}
```

Khi chúng ta click và button `Reload Page`, sẽ không có chuyện gì xảy ra, bởi vì Angular tìm thấy chúng ta đang ở trong chính trang cần điều hướng, cho nên nó sẽ không làm gì cả.

Bây giờ chúng ta thử xóa dấu `/` trước `servers` xem chuyện gì xảy ra.

```ts
onReload() {
  this.router.navigate(['servers']);
}
```

Khi click và button `Reload Page` Vẫn không có gì xảy ra, kỳ lạ ghê. Lẽ ra nó phải báo lỗi như bài trước chúng ta sử dụng `routerLink="servers"` chứ? Tại sao nó không có lỗi?

Tại vì khi sử dụng `routerLink`, Angular biết trang hiện tại là trang nào, cho nên khi sử dụng `routerLink="servers"` trong Servers Page thì nó sẽ điều hướng đến `localhost:4200/servers/servers`, mà trang này lại không có cho nên nó sẽ hiển thị lỗi. Tuy nhiên khi chúng ta sử dụng `this.router.navigate(['servers'])` thì Angular không xác định được chúng ta đang ở trang nào, cũng không xác định được trang `servers` là trang nào cho nên nó không xử lý được.

Để Angular biết chúng ta đang ở trang nào, thì chúng ta cần sử dụng ActivatedRoute` như sau:

```ts
import { ActivatedRoute, Router } from '@angular/router';

@Component({
  selector: 'app-servers',
  templateUrl: './servers.component.html',
  styleUrls: ['./servers.component.css'],
})
export class ServersComponent implements OnInit {
  constructor(private router: Router, private route: ActivatedRoute) {}

  onReload() {
    this.router.navigate(['servers'], { relativeTo: this.route });
  }
}
```

Lúc này, khi chúng ta click và button `Reload Page` thì nó sẽ hiển thị lỗi tương nhự như khi sử dụng `routerLink`

### 132 Passing Parameters to Routers

Chúng ta thêm `route` sau vào `appRoutes` để xem chi tiết một `user` trong `UserComponent` với `id` là một tham số động

```ts
const appRoutes: Routes = [{ path: 'users/:id', component: UserComponent }];
```

### 133 Fetching Route Parameters

Chúng ta cập nhật lại route user như sau:

```ts
const appRoutes: Routes = [
  { path: 'users/:id/:name', component: UserComponent },
];
```

Bây giờ để bắt lấy 2 giá trị `id` và `name` chúng ta sử dụng 'this.route.snapshot.params' như sau:

user.component.ts

```ts
import { ActivatedRoute } from '@angular/router';
...
export class UserComponent implements OnInit {
  user: {id: number, name: string};

  constructor(private route: ActivatedRoute) { }

  ngOnInit() {
    this.user = {
      id: this.route.snapshot.params.id,
      name: this.route.snapshot.params.name
    };
  }

}
```

### 134 Fetching Route Parameters Reactively

Chúng ta cập nhật lại file user.component.html lại như sau:

```html
<p>User with ID {{ user.id }} loaded.</p>
<p>User name is {{ user.name }}</p>
<a [routerLink]="['/users', 10, 'Anna']">Load Anna (10)</a>
```

Khi click vào button `Load Anna (10)` chúng ta thấy URL đã thay đổi thành `http://localhost:4200/users/10/Anna` nhưng giá trị trong trang không phải đổi. Bởi sau khi click, Angular sẽ điều hướng đến URL tương ứng, tuy nhiên nó nhận thấy rằng trang này đang mở và đã load rồi, cho nên nó không load lại, và đó là lý do vì sao giá trị trong trang không thay đổi mặc dù URL đã thay đổi

Để giải quyết vấn đề này, chúng ta sẽ sử dụng `this.route.params` thay cho `this.route.snapshot.params` như sau:

```ts
ngOnInit() {
  this.user = {
    id: this.route.snapshot.params.id,
    name: this.route.snapshot.params.name
  };
  this.route.params.subscribe(
    (params: Params) => {
      this.user.id = params.id;
      this.user.name = params.name;
    }
  );
}
```

Hàm `this.route.params` là một `Observable`, nó sẽ lắng nghe và cập nhật mỗi khi có sự thay đổi từ các tham số

### 135 An Important Note about Route Observables

Trong bài trước chúng ta sử dụng `this.route.params.subscribe` để cập nhật giá trị khi có thay đổi, hàm này là một `Observable` và nó sẽ chạy ngầm và luôn được lưu trong bộ nhớ dù cho `Component` có bị `destroy`. Cho nên chúng ta cần đăng ký một `Subscription` cho nó để có thể `destroy` nó khi cần.

```ts
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Params } from '@angular/router';
import { Subscription } from 'rxjs/Subscription';

@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css'],
})
export class UserComponent implements OnInit, OnDestroy {
  user: { id: number; name: string };
  paramsSubscription: Subscription;

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    this.paramsSubscription = this.route.params.subscribe((params: Params) => {
      this.user.id = params.id;
      this.user.name = params.name;
    });
  }

  ngOnDestroy() {
    this.paramsSubscription.unsubscribe();
  }
}
```

Bây giờ, khi chúng ta rời khỏi trang này, paramsSubscription cũng sẽ được destroy theo để giải phóng bộ nhớ.

### 136 Passing Query Parameters and Fragments

- Query Parameters là phần sau dấu `?`
- Fragments là phần sau dấu `#`

Bây giờ chúng ta muốn link đến `http://localhost:4200/servers/5/edit?allowEdit=1#%20loading` thì làm thế nào trong HTML?

```html
<a
  [routerLink]="['/servers/', 5, 'edit']"
  [queryParams]="{allowEdit: '1'}"
  fragment="loading"
>
  {{ server.name }}
</a>
```

OK. Bây giờ chúng ta muốn link đến URL đó nhưng sử dụng TS thì làm thế nào?

```ts
onLoadServer() {
  this.router.navigate(['/servers', 5, 'edit'], {queryParams: {allowEdit: '1'}, fragment: 'loading'});
}
```

### 137 Retrieving Query Parameters and Fragments

Để lấy được `Query Parameters` và `Framents` chúng ta có thể sử dụng `snapshot` như sau:

```ts
ngOnInit() {
  console.log(this.route.snapshot.queryParams);
  console.log(this.route.snapshot.fragment);
}
```

hoặc

```ts
ngOnInit() {
  this.route.queryParams.subscribe();
  this.route.fragment.subscribe();
}
```

> Lưu ý: khi dùng snapshot thì Component chỉ chạy lần đầu khi khởi tạo, nếu ngay tại Component đó, chúng ta gọi lại chính nó với tham số URL khác thì URL sẽ thay đổi nhưng giá trị của `Query Parameters` và `Framents` sẽ không được cập nhật. Còn `this.route.queryParams` và `this.route.fragment` là các Observable và nó sẽ chạy ngầm để có thể cập nhật giá trị khi có bất kỳ thay đổi nào. Cũng cần lưu ý rằng cần `unsubscribe` nó khi `Destroy` để giải phóng bộ nhớ.

### 138 Practicing and some Common Gotchas

Bây giờ chúng ta sẽ routing từ users.component.html sang UserComponent như sau:

```html
<a
  [routerLink]="['/users', user.id, user.name]"
  class="list-group-item"
  *ngFor="let user of users"
>
  {{ user.name }}
</a>
```

Tiếp theo chúng ta sẽ routing từ servers.component.html sang ServerComponent như sau:

Đầu tiên là thêm `routing` vào `app.module.ts`

```ts
const appRoutes: Routes = [{ path: 'servers/:id', component: ServerComponent }];
```

Sau đó cập nhật `routerLink` trong `servers.html.component.html`

```html
<div class="row">
  <div class="col-xs-12 col-sm-4">
    <div class="list-group">
      <a
        [routerLink]="['/servers/', server.id]"
        [queryParams]="{allowEdit: '1'}"
        fragment="loading"
        href="#"
        class="list-group-item"
        *ngFor="let server of servers"
      >
        {{ server.name }}
      </a>
    </div>
  </div>
  <div class="col-xs-12 col-sm-4">
    <button class="btn btn-primary" (click)="onReload()">Reload Page</button>
    <app-edit-server></app-edit-server>
    <hr />
    <!-- <app-server></app-server> -->
  </div>
</div>
```

Cuối cùng là `retrieving` `params` trong `server.component.ts`

```ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Params } from '@angular/router';

import { ServersService } from '../servers.service';

@Component({
  selector: 'app-server',
  templateUrl: './server.component.html',
  styleUrls: ['./server.component.css'],
})
export class ServerComponent implements OnInit {
  server: { id: number; name: string; status: string };

  constructor(
    private serversService: ServersService,
    private route: ActivatedRoute
  ) {}

  ngOnInit() {
    const id = +this.route.snapshot.params['id'];
    this.server = this.serversService.getServer(id);
    this.route.params.subscribe((params: Params) => {
      this.server = this.serversService.getServer(+params['id']);
    });
  }
}
```

> Lưu ý: `params` truyền qua `URL` luôn có kiểu `string`, do đó cần lưu ý để tránh bị lỗi. Trong ví dụ trên chúng ta thêm dấu `+` vào trước `this.route.snapshot.params['id']` và `params['id']` để ép kiểu `string` sang `number`

### 139 Setting up Child (Nested) Routes

Chúng ta sẽ cập nhật lại ứng dụng sử dụng `Child Routes` như sau:

Đầu tiên là cập nhật lại `apppRoutes` trong `app.module.ts`

```ts
const appRoutes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'servers',
    component: ServersComponent,
    children: [
      { path: ':id', component: ServerComponent },
      { path: ':id/edit', component: EditServerComponent },
    ],
  },
  {
    path: 'users',
    component: UsersComponent,
    children: [{ path: ':id/:name', component: UserComponent }],
  },
];
```

Chỉ cần thêm mảng `children` và xóa phần tiền tố của `Parent Routes` trong `Child Routes` là được.

Tiếp theo là thêm `<router-outlet></router-outlet>` vào file `HTML` của `Parent Component`, nơi cần load `Child Routes`

servers.component.html

```html
<div class="col-xs-12 col-sm-4">
  <router-outlet></router-outlet>
  <!-- <button class="btn btn-primary" (click)="onReload()">Reload Page</button> -->
  <!-- <app-edit-server></app-edit-server> -->
  <!-- <hr> -->
  <!-- <app-server></app-server> -->
</div>
```

users.component.html

```html
<div class="col-xs-12 col-sm-4">
  <router-outlet></router-outlet>
  <!-- <app-user></app-user> -->
</div>
```

### 140 Using Query Parameters

Bây giờ chúng ta thêm button Edit Server vào server.component.html:

```html
<button class="btn btn-primary" (click)="onEdit()">Edit Server</button>
```

Khi click, chúng ta sẽ điều hướng đến trang edit trong server.component.ts như sau:

```ts
onEdit() {
  // this.router.navigate(['/servers', this.server.id, 'edit']);
  this.router.navigate(['edit'], {relativeTo: this.route});
}
```

Bây giờ chúng ta chỉ muốn cho phép Edit nếu Server có ID là 3 thì chúng ta sẽ làm như sau:

servers.component.html

```html
<div class="list-group">
  <a
    [routerLink]="['/servers/', server.id]"
    [queryParams]="{allowEdit: server.id === 3 ? '1' : '0'}"
    fragment="loading"
    href="#"
    class="list-group-item"
    *ngFor="let server of servers"
  >
    {{ server.name }}
  </a>
</div>
```

edit-server.component.ts

```ts
allowEdit = false;
...
ngOnInit() {
  this.route.queryParams.subscribe(
    (queryParams: Params) => {
      this.allowEdit = queryParams.allowEdit === '1' ? true : false;
    }
  );
}
```

### 141 Configuring the Handling of Query Parameters

Trong bài trước chúng ta thấy có một vấn đề là ở trang `server` chúng ta có `URL` kèm theo `Query Parameters` và `Fragments`. Tuy nhiên khi `click` và `Edit Server` thì `Query Parameters` và `Fragments` không còn nữa.

Để giữ `Query Parameters` chúng ta sử dụng `queryParamsHandling` như sau:

server.component.ts

```ts
onEdit() {
  this.router.navigate(['edit'], {relativeTo: this.route, queryParamsHandling: 'preserve'});
}
```

### 142 Redirecting and Wildcard Routes

Wow, chúng ta đã học khá nhiều về Routing và cũng đã sắp xong phần này. Tuy nhiên còn 1 vấn đề chúng ta cần giải quyết, đó là khi chúng ta mở một trang chưa được định nghĩa trong appRoutes thì sẽ bị lỗi.

Chúng ta sẽ giải quyết vấn đề này như sau:

Đầu tiên chúng ta sẽ tạo một trang PageNotFound

```c,d
ng g c page-not-found
```

Sau đó chúng ta sẽ cập nhật lại appRoutes như sau:

app.module.ts

```ts
const appRoutes: Routes = [
  { path: 'not-found', component: PageNotFoundComponent },
  { path: '**', redirectTo: '/not-found' },
];
```

Khi chúng ta mở một trang bất kỳ chưa được xác định, route tương ứng sẽ là `**`, Angular sau đó sẽ `redirectTo` `/not-found`

> Lưu ý: `path: '**'` phải để cuối cùng, nếu không những routes sau nó sẽ không thể mở được. Vì Angular sẽ duyệt routes theo thứ tự từ trên xuống dưới.

### 143 Important Redirection Path Matching

Vẫn chưa hiểu nó nói gì :v

### 144 Outsourcing the Route Configuration

Trong bài này, chúng ta sẽ chuyển appRoutes ra ngoài một file riêng là `app-routing.module.ts` như sau:

```ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { HomeComponent } from './home/home.component';
import { PageNotFoundComponent } from './page-not-found/page-not-found.component';
import { EditServerComponent } from './servers/edit-server/edit-server.component';
import { ServerComponent } from './servers/server/server.component';
import { ServersComponent } from './servers/servers.component';
import { UserComponent } from './users/user/user.component';
import { UsersComponent } from './users/users.component';

const appRoutes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'servers',
    component: ServersComponent,
    children: [
      { path: ':id', component: ServerComponent },
      { path: ':id/edit', component: EditServerComponent },
    ],
  },
  {
    path: 'users',
    component: UsersComponent,
    children: [{ path: ':id/:name', component: UserComponent }],
  },
  { path: 'not-found', component: PageNotFoundComponent },
  { path: '**', redirectTo: '/not-found' },
];

@NgModule({
  imports: [RouterModule.forRoot(appRoutes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

Sau đó chúng ta cập nhật lại giá trị `imports` trong app.module.ts như sau:

```ts
imports: [BrowserModule, FormsModule, AppRoutingModule],
```

### 145 An Introduction to Guards

Guards về cơ bản là một đoạn code mà chúng ta muốn thực thi trước khi route được tải hoặc sau khi rời đi

Ví dụ khi một user muốn mở trang Edit Server, chúng ta sẽ sử dụng Guards để kiểm tra xem User đó có quyền mở trang Edit Server không trước khi chuyển hướng ứng dụng đến trang đó.

### 146 Protecting Routes with canActivate

Chúng ta sẽ tạo một AuthService như sau:

auth.service.ts

```ts
export class AuthService {
  loggedIn = false;

  isAuthenticated() {
    const promise = new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(this.loggedIn);
      }, 800);
    });
    return promise;
  }

  login() {
    this.loggedIn = true;
  }

  logout() {
    this.loggedIn = false;
  }
}
```

Trong AuthService chúng ta có hàm mô phỏng login/logout và hàm isAuthenticated để trả về trạng thái đang login hay không

Tiếp theo chúng ta sẽ tạo một Guard:

auth-guard.service.ts

```ts
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  CanActivate,
  Router,
  RouterStateSnapshot,
} from '@angular/router';
import { Observable } from 'rxjs';

import { AuthService } from './auth.service';

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean {
    return this.authService.isAuthenticated().then((authenticated: boolean) => {
      if (authenticated) {
        return true;
      } else {
        this.router.navigate(['/']);
      }
    });
  }
}
```

Trong `AuthGuard` chúng ta sẽ xác định hàm `canActivate` và return hàm `isAuthenticated()` từ `AuthService`.

Cuối cùng chúng ta thêm thuộc tính `canActivate` vào routes cần sử dụng `Guard`

app-routing.module.ts

```ts
{
  path: 'servers',
  canActivate: [AuthGuard],
  component: ServersComponent,
  children: [
    { path: ':id', component: ServerComponent },
    { path: ':id/edit', component: EditServerComponent },
  ],
},
```

Cơ bản thì khi user muốn truy cập trang `/servers` thì ứng dụng sẽ kiểm tra hàm `canActivate` trong `AuthGuard`, hàm này lại đi gọi hàm `isAuthenticated` trong `AuthService`, nếu `user` đã `login` thì hàm này sẽ trả về `true` và ứng dụng sẽ chuyển đến trang cần mở, còn nếu không thì sẽ trả về trang gốc

### 147 Protecting Child (Nested) Routes with canActivateChild

Bây giờ chúng ta muốn khi truy cập `Servers` tab thì nó vẫn hiển thị danh sách `Server`, nhưng chỉ sử dụng `Guard` khi user click vào xem chi tiết từng `Server` thì làm thế nào?

Để giải quyết vấn đề này thì chúng ta sẽ sử dụng thuộc tính `canActivateChild` như sau:

auth-guard.service.ts

```ts
...
@Injectable()
export class AuthGuard implements CanActivate, CanActivateChild {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate() {
    ...
  }

  canActivateChild(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean {
    return this.canActivate(route, state);
  }
}
```

Sau đó chúng ta thêm canActivateChild vào app-routing.module.ts như sau:

```ts
{
  path: 'servers',
  // canActivate: [AuthGuard],
  canActivateChild: [AuthGuard],
  component: ServersComponent,
  children: [
    { path: ':id', component: ServerComponent },
    { path: ':id/edit', component: EditServerComponent },
  ],
},
```

### 148 Using a Fake Auth Service

Bây giờ chúng ta tạo 2 buttons để mô phỏng 2 chức năng Login và Logout trong HomePage như sau:

```HTML
<button class="btn btn-default" (click)="onLogin()">Login</button>
<button class="btn btn-default" (click)="onLogout()">Logout</button>
```

```ts
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';
import { AuthService } from '../auth.service';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.css'],
})
export class HomeComponent implements OnInit {
  constructor(private router: Router, private authService: AuthService) {}

  ngOnInit() {}

  onLogin() {
    this.authService.login();
  }

  onLogout() {
    this.authService.logout();
  }
}
```

### 149 Controlling Navigation with canDeactivate

Trong bài này chúng ta sẽ sử dụng `canDeactivate` để kiểm tra sau khi user cập nhật nội dung trong `EditServerComponent` và rời khỏi trang nhưng chưa lưu

Đầu tiên chúng ta sẽ thêm biến changeSaved vào `EditServerComponent` để lưu trạng thái

```ts
changesSaved = false;
...
onUpdateServer() {
  this.serversService.updateServer(this.server.id, {
    name: this.serverName,
    status: this.serverStatus,
  });
  this.changesSaved = true;
  this.router.navigate(['../'], { relativeTo: this.route });
}
```

Tiếp theo chúng ta tạo file `can-deactivate-guard.service.ts`

```ts
import {
  ActivatedRouteSnapshot,
  CanDeactivate,
  RouterStateSnapshot,
} from '@angular/router';
import { Observable } from 'rxjs';

export interface CanComponentDeactivate {
  canDeactivate: () => Observable<boolean> | Promise<boolean> | boolean;
}

export class CanDeactivateGuard
  implements CanDeactivate<CanComponentDeactivate> {
  canDeactivate(
    component: CanComponentDeactivate,
    currentRoute: ActivatedRouteSnapshot,
    currentState: RouterStateSnapshot,
    nextState?: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean {
    return component.canDeactivate();
  }
}
```

Tiếp theo chúng ta thêm `CanDeactivateGuard` vào `app-routing.module.ts`

```ts
{ path: ':id/edit', component: EditServerComponent, canDeactivate: [CanDeactivateGuard] },
```

Tiếp tục thêm vào `app.module.ts`

```ts
providers: [ServersService, AuthGuard, AuthService, CanDeactivateGuard],
```

Cuối cùng chúng ta cập nhật lại file `edit-server.component.ts`

```ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Params, Router } from '@angular/router';
import { Observable } from 'rxjs';

import { ServersService } from '../servers.service';
import { CanComponentDeactivate } from './can-deactivate-guard.service';

@Component({
  selector: 'app-edit-server',
  templateUrl: './edit-server.component.html',
  styleUrls: ['./edit-server.component.css'],
})
export class EditServerComponent implements OnInit, CanComponentDeactivate {
  server: { id: number; name: string; status: string };
  serverName = '';
  serverStatus = '';
  allowEdit = false;
  changesSaved = false;

  constructor(
    private serversService: ServersService,
    private route: ActivatedRoute,
    private router: Router
  ) {}

  ngOnInit() {
    ...
    const id = +this.route.snapshot.params.id;
    this.server = this.serversService.getServer(id);
    this.serverName = this.server.name;
    this.serverStatus = this.server.status;
  }
  ...
  canDeactivate(): Observable<boolean> | Promise<boolean> | boolean {
    if (!this.allowEdit) {
      return true;
    }
    if ((this.serverName !== this.server.name || this.serverStatus !== this.server.status) && !this.changesSaved) {
      return confirm('Do you want to  discard the changes?');
    } else {
      return true;
    }
  }
}
```

### 150 Passing Static Data to a Route

Trong bài này chúng ta sẽ học cách truyền dữ liệu tĩnh qua `Route`

Chúng ta sẽ tạo một `ErrorPageComponent` để hiển thị `errorMessage` từ `Route` thông qua tham số `data`

```cmd
ng g c error-page
```

error-page.component.ts

```ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Data } from '@angular/router';

@Component({
  selector: 'app-error-page',
  templateUrl: './error-page.component.html',
  styleUrls: ['./error-page.component.css'],
})
export class ErrorPageComponent implements OnInit {
  errorMessage: string;

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    // this.errorMessage = this.route.snapshot.data['message'];
    this.route.data.subscribe((data: Data) => {
      this.errorMessage = data['message'];
    });
  }
}
```

error-page.component.html

```html
<p>{{ errorMessage }}</p>
```

Tiếp theo chúng ta sẽ cập nhật lại `app-routing.module.ts`

```ts
const appRoutes: Routes = [
  ...// { path: 'not-found', component: PageNotFoundComponent },
  {
    path: 'not-found',
    component: ErrorPageComponent,
    data: { message: 'Error 404!' },
  },
  { path: '**', redirectTo: '/not-found' },
];
```

### 151 Resolving Dynamic Data with the resolve Guard

Trong bài này chúng ta sẽ học cách sử dụng `Resolver`

Ý tưởng là chúng ta sẽ tải data và truyền vào Component trước khi nó được tạo

Đầu tiên chúng ta sẽ tạo file `server-resolver.service.ts` để lấy thông tin một `Server` theo `ID`

```ts
import { Injectable } from '@angular/core';
import {
  Resolve,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
} from '@angular/router';
import { Observable } from 'rxjs';
import { ServersService } from '../servers.service';

interface Server {
  id: number;
  name: string;
  status: string;
}

@Injectable({ providedIn: 'root' })
export class ServerResolver implements Resolve<Server> {
  constructor(private serversService: ServersService) {}
  resolve(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<Server> | Promise<Server> | Server {
    return this.serversService.getServer(+route.params['id']);
  }
}
```

Tiếp theo chúng ta thêm `Resolver` vào `app-routing.module.ts`

```ts
const appRoutes: Routes = [
  ...
  {
    path: ':id',
    component: ServerComponent,
    resolve: { server: ServerResolver },
  },
  ...
];
```

Cuối cùng chúng ta cập nhật `server.component.ts`

```ts
ngOnInit() {
  this.route.data.subscribe((data: Data) => {
    this.server = data['server'];
  });
  // const id = +this.route.snapshot.params['id'];
  // this.server = this.serversService.getServer(id);
  // this.route.params.subscribe(
  //   (params: Params) => {
  //     this.server = this.serversService.getServer(+params['id']);
  //   }
  // );
}
```

### 152 Understanding Location Strategies

Đến đây chúng ta đã cơ bản học xong phần Routing, phần này khá dài vì nó là một chức năng quan trọng trong tất cả ứng dụng Angular

Tất cả mọi thứ hoạt động tốt, tuy nhiên nếu chúng ta đưa ứng dụng Angular này lên `Web Server` thì có thể nó không hoạt động đúng. Bởi vì khi build, tất cả source sẽ được gói vào trong file `index.html`. Nếu khi chúng ta truy cập vào domain.com/server thì nó hiểu răng chúng ta muốn mở file server.html và gây ra lỗi 404.

Để giải quyết vấn đề này, chúng ta có 1 cách đó là sử dụng `useHash`

app-routing.module.ts

```ts
@NgModule({
  imports: [RouterModule.forRoot(appRoutes, { useHash: true })],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

Lúc này `http://localhost:4200/` sẽ được đổi thành `http://localhost:4200/#/` để cho Web Server biết là chỉ cần quan tâm đến phần URL trước `#` và bỏ qua phần ở sau.

### 153 Wrap Up
