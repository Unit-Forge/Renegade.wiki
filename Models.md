# Models
The following models are used in Renegade.

## Application  
### User
The Base User model used as authenticate users on the application.  
```php
namespace Renegade\Models\Access\User
 
Schema:
     id: integer,  
     name: string,  
     email: string|unique,  
     password: string|nullable,  
     status: tinyint,  
     confirmation_code: string|nullable,  
     confirmed: tinyint,  
     remember_token: string|nullable,  
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```


