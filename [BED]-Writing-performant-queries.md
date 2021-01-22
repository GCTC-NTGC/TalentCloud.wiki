## Introduction

Retrieving data from the database and displaying it on the frontend, either with server-side rendered templates or through an API request, is probably the most common operation for the application. It's important to be mindful of how this data is retrieved, especially when dealing with large quantities of data.

## How Laravel handles queries

Laravel's ORM (known as [Eloquent](https://laravel.com/docs/8.x/eloquent)) is very powerful, but there are a few things to keep in mind when building queries with it. If you're familiar with SQL syntax for retrieving data, you can do pretty much all of the same things through Eloquent properties and methods. Unfortunately the power and simplicity of the ORM can hide some underlying performance issues if you aren't looking for them. The biggest one being retrieving relationships.

Eloquent allows you to [request relationships at any time](https://laravel.com/docs/8.x/eloquent-relationships#relationship-methods-vs-dynamic-properties), which is very convenient. For example if you have a `User` model that has a relationship to a `Post` model (one to many) you can do something like
```php
use App\Models\User;

$user = User::find(1);

foreach ($user->posts as $post) {
    // Do something with each $post model.
}
```
This is called _lazy loading_ where Laravel won't query for the `Post` models during `$user = User::find(1);`, but only when asked to get them, in this case when you write `$user->posts`. Overall this helps save on queries, since you don't often need every relationship for the model you retrieve, and all of the relationships of the relationships, etc. However, if you _*do*_ know you need a relationship, it's much better to ask for it ahead of time than let Laravel get it lazily.

Consider the following example:
```php
use App\Models\User;
...
$users = User::all();

return view('home', [
  'users' => $users,
]);
...
```
and in the corresponding `home` template:
```twig
<div class="users-list">
  {% for user in users %}
    <div class="user-card">
      <p>{user.name}</p>
      <ul class="post-previews">
      {% for post in user.posts %}
        <li><a href="{post.url}">{post.preview_title}</a></li>
      {% endfor %}
      </ul>
    </div>
  {% endfor %}
</div>
```
This seems like a pretty reasonable setup to display a list of users and some of their post links for reading, but the way this is written is going to cause quite a few duplicate queries. Every loop iteration of `user` will cause a new `SELECT * FROM posts WHERE user_id = user.id` (known as the `N + 1 query problem`) because of the `for post in user.posts` call in the Twig template. This situation isn't exclusive to template rendering either, it can happen anywhere you use Laravel's dynamic property accessors.

## How to resolve N + 1 queries

Laravel has a couple convenient ways to handle this situation, called [eager loading](https://laravel.com/docs/8.x/eloquent-relationships#eager-loading)

For the above example, in the controller we would instead write:
```php
use App\Models\User;
...
$users = User::with('posts')->get();

return view('home', [
  'users' => $users,
]);
...
```
This will execute two queries, one to retrieve all of the users, and another to retrieve all posts for all users. In the above example, it would execute one query for all users, and then a query for each user to retrieve all of their posts. If we had 100 users, this would mean 101 queries (n + 1).

If you find yourself writing the same `with()` clause for a given model every time you retrieve it, you can set up a model to [eager load a relationship by default](https://laravel.com/docs/8.x/eloquent-relationships#eager-loading-by-default). Keep in mind unless everyone on the team knows about both of these options and how to use them, using both can lead to some unclear behaviour with query results.