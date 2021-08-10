LARP Boss uses [spatie/laravel-permission](https://github.com/spatie/laravel-permission) for User/Role/Permission configuration

The following roles are included in the LARP Boss core application:

Independent Roles: 
* SuperAdmin
* WebAdmin
* GlobalAdmin

Dependent Roles: Users need to be assigned a role AND have a corresponding relationship with a local chapter
* LocalAdmin
* LocalStoryteller
* Member