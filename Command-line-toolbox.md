## Artisan commands

#### panichd:demo-rollback
Delete everything added by the Demo Seeder (categories, tickets, users, agents...) except priorities and statuses, that may be added before intentionally

#### panichd:wipe-off-lists
It lets you delete all content from categories, priorities or statuses. Or all of them together.

#### panichd:wipe-off-tickets
Delete all tickets and truncate ticket table to reset autoindex

## Seeders
### Basic seeder
Includes basic priorities and statuses lists and also a category

`php artisan db:seed --class=PanicHD\\PanicHD\\Seeds\\Basic`

You can also add any of the lists separately as they have their own seeder files:
* Basic priorities `php artisan db:seed --class=PanicHD\\PanicHD\\Seeds\\BasicPriorities`
* Basic statuses `php artisan db:seed --class=PanicHD\\PanicHD\\Seeds\\BasicStatuses`

### DemoDataSeeder
It creates demo users, agents, categories with tags and tickets

`php artisan db:seed --class=PanicHD\\PanicHD\\Seeds\\DemoDataSeeder`

Remember you can rollback it using the artisan command [panichd:demo-rollback](#panichddemo-rollback)