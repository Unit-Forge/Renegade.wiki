# Models
The following models are used in Renegade.  

## Application Models
### Category
Used to represent categories for articles on the site  
```php
namespace Renegade\Models\Site\Category
 
Schema:
     id: integer,  
     parent_id: unsigned integer,  
     order: integer|default:1,
     name: string,   
     slug: string|unique,   
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```

### Page
Used to represent pages on the site  
```php
namespace Renegade\Models\Site\Page
 
Schema:
     id: integer,  
     title: string, 
     excerpt: text, 
     body: text, 
     slug: string|unique,
     meta_description: text|nullable,  
     meta_keywords: text|nullable,  
     status: integer|default:0,  
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```

### Menu
Used to represent menus on the site  
```php
namespace Renegade\Models\Site\Menu
 
Schema:
     id: integer,   
     name: string|unique,
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```

### Menu Item
Used to represent menu items on the site  (one menu to many menu items)
```php
namespace Renegade\Models\Site\MenuItem
 
Schema:
     id: integer,  
     menu_id: unsigned integer|nullable,  
     title: string,  
     url: string,  
     target: string|default:"_self",
     icon_class: string|nullable,
     color: string|nullable,
     parent_id: integer|nullable,
     order: integer,          
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```

### Post
Used to represent posts on the site  (one category to many posts)
```php
namespace Renegade\Models\Site\Article
 
Schema:
     id: integer,  
     author_id: unsigned integer, 
     category_id: unsigned integer,  
     title: string, 
     seo_title: string|nullable, 
     excerpt: text, 
     body: text, 
     slug: string|unique,
     meta_description: text|nullable,  
     meta_keywords: text|nullable,  
     status: integer|default:0,  
     created_at: timestamp|nullable,  
     updated_at: timestamp|nullable,  
     deleted_at: timestamp|nullable
```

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
