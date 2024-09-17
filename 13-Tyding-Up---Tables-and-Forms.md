In this stage, I'm tidying up the tables and forms of the resources applying some advanced features of Filament.

#### Speaker Resource

##### Table

I've added the list of accepted talk as column in the Speaker table. The column is a relationship column with the `Talk`
model. The column has some interesting features: it is showing a bulleted list of the talks and it is expandable.

```php
Tables\Columns\TextColumn::make('acceptedTalks.title')
    ->translateLabel()
    ->bulleted()
    ->weight('medium')
    ->size(TextColumnSize::ExtraSmall)
    ->listWithLineBreaks()
    ->limitList(2)
    ->expandableLimitedList()
    ->toggleable(),
```

I added `copyable` method to `email` column, so the user can copy the email address with a click.

```php
 Tables\Columns\TextColumn::make('email')
     ->copyable()
     ->copyMessage(__('Copied to clipboard'))
     ->copyMessageDuration(1000)
     ->toggleable()
     ->fontFamily(FontFamily::Mono)
     ->searchable(),
```

I added a flag icon to the `country` column and the tooltip with the country name.

For the icon I've installed this package `outhebox/blade-flags`:

```bash
composer install outhebox/blade-flags
```

and then I used the `icon` method to add the flag icon:

```php
 Tables\Columns\TextColumn::make('country')
     ->icon(fn(Speaker $record) => $record->country === null ? '' : 'flag-country-' . Str::lower($record->country))
     ->iconPosition(IconPosition::After)
     ->tooltip(fn(Speaker $record) => $record->country === null ? '' : Countries::getOne($record->country))
     ->sortable() 
```

###### Custom Filter

I've added a toggle filter to show only speakers with accepted talks.

First of all I've added a new attribute to Spaker model:

```php
 protected function hasAcceptedTalks(): Attribute
 {
     return Attribute::make(
         get: fn () => $this->acceptedTalks()->exists(),
     );
 }
```
and then I've added the filter to the table:

```php
 Tables\Filters\Filter::make('has_accepted_talks')
     ->translateLabel()
     ->toggle()
     ->query(
         fn(Builder $query) => $query->whereHas('acceptedTalks'),
     ),
```

Here is the result:
<img width="1237" alt="speaker_table_flag_and_filter_01" src="https://github.com/user-attachments/assets/9b5537ba-f235-4a17-b36d-140cfcd9269b">

##### Form

I've reordered the Speaker form and converted to a Tabbed layout:
<img width="1248" alt="speaker_form_tabbed_layout_01" src="https://github.com/user-attachments/assets/fda74753-973c-48a5-9b07-580af410cca3">

For more information about advanced layouts: [Filament Form Builder - Layouts](https://filamentphp.com/docs/3.x/forms/layout/getting-started)

##### Talks Relation Manager

I've added `TalksRelationManager` to `SpeakerResource` to manage the talks of the speaker. The relation manager has a
table with the list of talks owned by the speaker and a `CrateAction` to create a new talk directly from the relation
manager.

#### Seeder

I've improved the `SpeakerFactory` to add a random avatar image to the speaker.

If you'd like to see the new data, you can run a new migration and seed with `mc:demo` command:

```bash
php artisan mc:demo
```