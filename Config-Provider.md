Custom service/instance cần sử dụng.

# Use Class
Có 2 class. real và mock

**book-mock.service.ts**

```
import { Injectable } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { Book, BookDocument } from './book.schema';

@Injectable()
export class BookMockService {
  constructor(@InjectModel(Book.name) private bookModel: Model<BookDocument>) {}

  mockFunction() {
    return 'mock data';
  }
}
```

**book.service.ts**
```
import { Injectable } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { Book, BookDocument } from './book.schema';

@Injectable()
export class BookService {
  constructor(@InjectModel(Book.name) private bookModel: Model<BookDocument>) {}

  realFunction() {
    return 'real data';
  }
}
```


**book.module.ts**
```
import { BookService } from './book.service';
@Module({
  imports: [
    MongooseModule.forFeature([{ name: Book.name, schema: BookSchema }]),
  ],
  controllers: [BookController],
  providers: [
    {
      provide: BookService,
      useClass: BookMockService,
    },
  ],
})
export class BookModule {}
```

# Use Value


# Factory


# Use exiting 