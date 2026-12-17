

## Milestone: Connect Products API to PostgreSQL

### Step 1 — Create the Products folder

Run this in your backend PowerShell terminal:  
`New-Item -ItemType Directory -Path .\src\products -Force`


### Step 2 — Create ProductsService

Create `src/products/products.service.ts`.  

Paste this code inside it:
```TypeScript
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service.js';

@Injectable()
export class ProductsService {
  constructor(private readonly prisma: PrismaService) {}

  getProducts() {
    return this.prisma.product.findMany({
      where: {
        isActive: true,
      },
      include: {
        category: true,
        images: {
          orderBy: {
            sortOrder: 'asc',
          },
        },
      },
      orderBy: {
        createdAt: 'desc',
      },
    });
  }
}
```

Understand these Prisma instructions:
- `product.findMany()` retrieves multiple products.
- `where` filters the records.
- `isActive: true` excludes inactive products.
- `include` retrieves related category and image records.
- `orderBy` sorts images and products.


### Step 3 — Create ProductsController

Create src/products/products.controller.ts.  
Paste this code inside it:

``` TypeScript
import { Controller, Get } from '@nestjs/common';
import { ProductsService } from './products.service.js';

@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  @Get()
  getProducts() {
    return this.productsService.getProducts();
  }
}
```

`@Controller('products')` establishes the route prefix.
`@Get()` handles GET requests to that prefix.


### Step 4 — Create ProductsModule

Create `src/products/products.module.ts`.

Paste this code inside it:
``` TypeScript
import { Module } from '@nestjs/common';
import { PrismaModule } from '../prisma/prisma.module.js';
import { ProductsController } from './products.controller.js';
import { ProductsService } from './products.service.js';

@Module({
  imports: [PrismaModule],
  controllers: [ProductsController],
  providers: [ProductsService],
})
export class ProductsModule {}
```


### Step 5 — Update AppModule

Open src/app.module.ts and replace its existing contents with:

``` TypeScript

import { Module } from '@nestjs/common';
import { ProductsModule } from './products/products.module.js';

@Module({
  imports: [ProductsModule],
})
export class AppModule {}
```


### Step 6 — Verify the implementation

Run:  
` npm run build `

Then start the backend:  
`npm run start:dev`

``` Powershell
Invoke-RestMethod http://localhost:3001/products
Invoke-RestMethod http://localhost:3001/products | ConvertTo-Json -Depth 10
```
If your database currently has no products, an empty array is correct.


#### Current architecture
Your request now follows this path:

`Frontend → ProductsController → ProductsService → PrismaService → PostgreSQL`

This is an important transition: your backend is no longer relying on hardcoded product data.


## Milestone: GET one product by ID

### Step 1 — Update ProductsService

Open `src/products/products.service.ts`.  
Update Import and Add `async getProductById(id: number)` inside `export class ProductsService`.

``` TypeScript
import { Injectable, NotFoundException } from '@nestjs/common';

async getProductById(id: number) {
    const product = await this.prisma.product.findUnique({
      where: {
        id,
      },
      include: {
        category: true,
        images: {
          orderBy: {
            sortOrder: 'asc',
          },
        },
      },
    });

    if (!product || !product.isActive) {
      throw new NotFoundException(`Product with ID ${id} not found`);
    }

    return product;
  }
```
Understand the important parts:
- `findUnique()` searches using a unique field—in this case, the primary key `id`.
- `await` waits for Prisma to finish the database query.
- `!product` means no matching record was found.
- `!product.isActive` prevents inactive products from being returned.
- `NotFoundException` produces an HTTP 404 response.


### Step 2 — Update ProductsController

Open `src/products/products.controller.ts` and add the new route inside `export class ProductsController`:

``` TypeScript
 @Get(':id')
  getProductById(@Param('id', ParseIntPipe) id: number) {
    return this.productsService.getProductById(id);
  }
```

### Step 3 — Build and test

Run:
`npm run build`

Then start the backend:
`npm run start:dev`

Test these requests from another PowerShell terminal:
```Powershell
# All products
Invoke-RestMethod http://localhost:3001/products  # [] if database is empty

# Product ID 1
Invoke-RestMethod http://localhost:3001/products/1   # 404 if product 1 doesn't exist

# Non-existent product
Invoke-RestMethod http://localhost:3001/products/999   # 404

# Invalid ID
Invoke-RestMethod http://localhost:3001/products/abc   # 400
```

## Clean up old Hardcoded codes and files

We can safely delete these three files:
- `src/app.controller.ts`
- `src/app.service.ts`
- `src/app.controller.spec.ts`
Run in PowerShell: 
``` Powershell
Remove-Item .\src\app.controller.ts
Remove-Item .\src\app.service.ts
Remove-Item .\src\app.controller.spec.ts
```

We are keeping `app.module.ts` and `main.ts`. They are still part of the application.

### Verify cleanup

Run:
```Powershell
Get-ChildItem .\src -Recurse -File -Include *.ts |
    Select-String -Pattern 'AppController|AppService|app.controller|app.service'
```

Expected: no results.

Then run:  
`npm run build`
  
  
Expected: successful build.


Your backend structure should now look approximately like this:
```
src/
│
├── main.ts
├── app.module.ts
│
├── products/
│   ├── products.module.ts
│   ├── products.controller.ts
│   └── products.service.ts
│
├── prisma/
│   ├── prisma.module.ts
│   └── prisma.service.ts
│
└── generated/
    └── prisma/
```
