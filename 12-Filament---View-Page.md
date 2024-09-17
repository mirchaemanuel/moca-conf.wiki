In this stage, I'm creating the view page for the Talk resource. The view page is a read-only page that displays the
details of a single record. The view page is useful for displaying detailed information about a record.

Filament allows you to create completely custom pages for the app with the command `php artisan make:filament-page`.

I've created the view page for the Talk resource with the following command:

```
> php artisan make:filament-page

 ┌ What is the page name? ──────────────────────────────────────┐
 │ ViewTalk                                                     │
 └──────────────────────────────────────────────────────────────┘

 ┌ Which resource would you like to create this in? ────────────┐
 │ Talk                                                         │
 └──────────────────────────────────────────────────────────────┘

 ┌ Which type of page would you like to create? ────────────────┐
 │ View                                                         │
 └──────────────────────────────────────────────────────────────┘

   INFO  Filament page [app/Filament/Resources/TalkResource/Pages/ViewTalk.php] created successfully.  

   INFO  Make sure to register the page in `TalkResource::getPages()`.  
```

Then I registered the page in the `getPages()` method of the `TalkResource`:

```php
    public static function getPages(): array
    {
        return [
            'index'  => Pages\ListTalks::route('/'),
            'create' => Pages\CreateTalk::route('/create'),
            'edit'   => Pages\EditTalk::route('/{record}/edit'),
            'view'   => Pages\ViewTalk::route('/{record}'),
        ];
    }
```

Then I registered the action `ViewAction` to the table:

```php
 ->actions([
     ActionGroup::make([
         Tables\Actions\EditAction::make(),
         Tables\Actions\ViewAction::make(),
         //...
```

The ViewPage is ready. It is just the read-only page with the details of the Talk record. I'd prefer to customize the
page with Infolist Builder of Filament.

#### Infolist Builder

Filament's infolist package allows you to render a read-only list of data about a particular entity. It's also used 
within other Filament packages, such as the Panel Builder for displaying app resources and relation managers, as well as
for action modals.

For more information: [Filament Infolist Builder](https://filamentphp.com/docs/3.x/infolists/getting-started)

First of all, we need to override the method `infolist` of the resource and then fill the schema with the fields we want
to display.

```php
    public static function infolist(Infolist $infolist): Infolist
    {
        return $infolist
            ->schema([
                //...
            ]);
    }
```

The result is:
<img width="1129" alt="talk_view_01" src="https://github.com/user-attachments/assets/528d944e-3b85-4ba6-8a50-28a576c1f4a7">


#### Reuse info list in the view page

You may decide that you want a resource's form and table to be identical to a relation manager's, and subsequently want 
to reuse the code you previously wrote. This is easy, by calling the form() and table() methods of the resource from the 
relation manager.

We can do the same with infolist to allow a modal view of the talk in the relation manager.

In `Conference\TaskRelationManager.php` I added this method call:

```php
    public function infolist(Infolist $infolist): Infolist
    {
        return TalkResource::infolist($infolist);
    }
```

and added a `ViewAction` in the table to open the modal:

```php
 ->actions([
     Tables\Actions\ViewAction::make(),
     //...
```

The result is:
<img width="1174" alt="conference_talk_relation_table_talkview" src="https://github.com/user-attachments/assets/aa21c24d-01d0-425f-8eae-391d464b876f">
