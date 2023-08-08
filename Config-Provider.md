# Use Class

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



# Use Value


# Factory


# Use exiting 