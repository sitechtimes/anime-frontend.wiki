## Variables

The search bar input value is stored in `text`.


The variables, `genre`, `years`, `sorts`, `seasons`, `statuses`, and `types`, hold the dropdown filter options.

These variables `media_genre`, `media_years`, media_`sorts`, `media_seasons`, `medoa_statuses`, and `media_types`, hold the dropdown filters the user has selected.

Changing the value of `animePerPage` will change the number of anime that will be displayed on the page.

***
## Dropdown Filter Options

```javascript 
for (let i = 2021; i >= 1990; i--) {
	years.value.push(i.toString());
}
```
This generates the individual years between 1990 to 2021 and pushes it to `years`.

* `sort`'s includes `Release Date`, `Name A-Z`, `Number of Episodes`, `Highest Rated`.
* `seasons`'s include `Winter`, `Spring`, `Summer`, `Fall`.
* `statuses`'s include `Currently Airing`, `Finished Airing`.
* `types`'s include `TV`, `Movie`, `OVA`, `ONA`, `Special`.

***

## Filter Function

```javascript
if (text.value.length > 0) {
    ...
} else {
    searchResult.push(...userStore.allAnime);
}
```

The function pushes all the available anime to the `searchResult` if the search bar is empty when the user tries to search for the anime.


