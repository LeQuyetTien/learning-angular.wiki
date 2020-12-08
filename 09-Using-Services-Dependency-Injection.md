### 104 Module Introduction

What are Services?

Khi có nhiều Component có dùng chung một hoặc một số chức năng thì thay vì chúng ta tạo chúng cho mỗi Component thì chúng ta sẽ tạo ra một nơi tập trung để xử lý chúng gọi là Services

### 105 Why would you Need Services

Thay vì truyền data lòng vòng giữa các Component như cách sử dụng Property và Event Binding thì chúng ta sẽ sử dụng Services để đơn giản hơn các thao tác

### 106 Creating a Logging Service

Chúng ta sẽ tạo một service cơ bản như sau:

logging.service.ts

```ts
export class LoggingService {
  logStatusChange(status: string) {
    console.log('A server status changed, new status: ' + status);
  }
}
```

Chúng ta sử dụng service này như sau:

new-account.component.ts

```ts
import { LoggingService } from '../logging.service';

export class NewAccountComponent {
  onCreateAccount(accountName: string, accountStatus: string) {
    const service = new LoggingService();
    service.logStatusChange(accountStatus);
    // console.log('A server status changed, new status: ' + accountStatus);
  }
}
```

Chỉ cần import, tạo mới class service và gọi hàm. Tuy nhiên đây không phải là cách làm đúng trong Angular. Chúng ta sẽ học trong bài sau

### 107 Injecting the Logging Service into Components

Để sử dụng Service trong Angular ta làm như sau:

1. Importing service

```ts
import { LoggingService } from '../logging.service';
```

2. Adding to providers

```ts
@Component({
  ...
  providers: [LoggingService]
})
```

3. Adding to constructor

```ts
constructor(private loggingService: LoggingService) {}
```

4. Calling in function

```ts
onCreateAccount(accountName: string, accountStatus: string) {
  this.loggingService.logStatusChange(accountStatus);
}
```

### 108 Creating a Data Service

Chúng ta tạo service như sau:

accounts.service.ts

```ts
export class AccountsService {
  accounts = [
    {
      name: 'Master Account',
      status: 'active',
    },
    {
      name: 'Testaccount',
      status: 'inactive',
    },
    {
      name: 'Hidden Account',
      status: 'unknown',
    },
  ];

  addAccount(name: string, status: string) {
    this.accounts.push({ name: name, status: status });
  }

  updateStatus(id: number, status: string) {
    this.accounts[id].status = status;
  }
}
```

Trong AccoutsService chúng ta có 1 mảng accounts và 2 hàm là addAccount và updateStatus. Bây giờ chúng ta có thể thay thế Output và EventEmitter bằng AccountsService.

Sau khi cập nhật, ứng dụng vẫn chạy bình thường nhưng khi chúng ta add/update account thì thông tin không được cập nhật. Chúng ta sẽ xử lý trong bài sau.

### 109 Understanding the Hierarchical Injector

Trong hình là phạm vi áp dụng của Service

![Hierarchical Injector](https://i.ibb.co/j3wSCgX/vlcsnap-2020-12-02-08h19m09s020.png)

### 110 How many Instances of Service Should It Be

Trong bài 109 chúng ta đã biết phạm vi áp dụng của Service. Quay lại vấn đề trong bài 108, khi chúng ta add/update account thì danh sách không được cập nhật.

Theo lý thuyết trong AppComponent chúng ta đã import AccountsService cho nên nó sẽ áp dụng cho tất cả component, cho nên lẽ ra nó nên hoạt động đúng. Tuy nhiên vấn đề ở đây là ở trong AccountComponent và NewAccountComponent chúng ta import AccountsServices một lần nữa, cho nên nó bị ghi đè và khi chúng ta add/update trong 2 component này thì nó không cập nhật được vào AccountsService trong AppComponent

Để giải quyết vấn đề này thì chúng ta chỉ cần gỡ bỏ provides AccountsService trong 2 component con là được, chỉ giữ lại provides trong AppComponent.

It works!

### 111 Injecting Services into Services

Chúng ta nên thêm services vào provides trong AppModule

Tiếp theo chúng ta sẽ chuyển logStatusChange vào AccountsService

```ts
import { LoggingService } from './logging.service';

export class AccountsService {
  accounts = [];

  constructor(private loggingService: LoggingService) {}

  addAccount(name: string, status: string) {
    this.accounts.push({ name: name, status: status });
    this.loggingService.logStatusChange(status);
  }

  updateStatus(id: number, status: string) {
    this.accounts[id].status = status;
    this.loggingService.logStatusChange(status);
  }
}
```

Tuy nhiên có một vấn đề và ứng dụng sẽ không chạy. Để nó hoạt động chúng ta cần phải thêm @Injectable như sau:

```ts
import { Injectable } from '@angular/core';

import { LoggingService } from './logging.service';

@Injectable()
export class AccountsService {}
```

> Lưu ý: không phải tất cả service đều cần sử dụng @Injectable. Chỉ cần phải thêm @Injectable nếu trong service đó có sử dụng một Service khác. Tuy nhiên Angular đề nghị nên sửa thêm @Injectable cho tất cả Service :))

### 112 Using Services for Cross-Component Communication

Ví dụ bây giờ chúng ta muốn bắt sự kiện khi một status thay đổi trong `NewAccountComponent` từ `AccountComponent` thì làm thế nào?

Chúng ta sẽ làm như sau:

1. Đầu tiên là sử dụng `EventEmitter` trong `AccountsService`

```ts
statusUpdated = new EventEmitter<string>();
```

2. Tiếp theo là `emit` `status` khi có thay đổi trong `AccountComponent`

```ts
this.accountsService.statusUpdated.emit(status);
```

3. Cuối cùng là `subscribe` event trong `NewAccountComponent`

```ts
this.accountsService.statusUpdated.subscribe((status: string) =>
  alert('New Status: ' + status)
);
```

### 113 Services in Angular 6

Từ Angular 6+, chúng có thể sử dụng

```ts
@Injectable({providedIn: 'root'})
export class MyService { ... }
```

thay cho:

```ts
export class MyService { ... }
```

và

```ts
import { MyService } from './path/to/my.service';

@NgModule({
  ...
  providers: [MyService]
})
export class AppModule { ... }
```

Cái này là lazy loading, services sẽ không import ngay từ đầu, mà chỉ được sử dụng khi cần.

### 114 [OPTIONAL] Assignment Solution

