# Models
The following models are used in Renegade.  
  
## User Model and Relationships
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

### Application
Used to represent the application of a user (one user to one application)
```php
namespace Renegade\Models\Access\User\Application
 
Schema:
     id: integer,  
     user_id: unsigned integer,
     application: json,
     status: integer|default:0
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```  

### Teamspeak
Used to represent the teamspeak identity for a user (one user to many)
```php
namespace Renegade\Models\Access\User\Teamspeak
 
Schema:
     id: integer,  
     user_id: unsigned integer,
     uuid: string|unique,
     description: string,
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```  

## Unit Models
### Rank  
Used to represent Ranks
```php
namespace Renegade\Models\Unit\Rank
 
Schema:
     id: integer,  
     name: string,
     teamspeak_id: unsigned integer|nullable,
     next_rank_id: unsigned integer|nullable,  
     order: unsigned integer|default:0,  
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```
