## Variables

The search bar input value is stored in `text`.


The variables, `genre`, `years`, `sorts`, `seasons`, `statuses`, and `types`, hold the dropdown filter options.

These variables `media_genre`, `media_years`, media_`sorts`, `media_seasons`, `medoa_statuses`, and `media_types`, hold the dropdown filters the user has selected.

Changing the value of `animePerPage` will change the number of anime that will be displayed on the page.

***
## Dropdown Filter Options

```javascript
userStore.getAllGenre().then((genreArr) => {
    genreArr!.forEach((genre: { genre: string }) => {
        genres.value.push(genre.genre);
    });
});
```
Located inside the `onMounted` function, this gets all the genres using the userStore `getAllGenre` function and updates the value of `genres`.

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

### Order of Filter Operations
1. [Search Filter](https://github.com/sitechtimes/anime-frontend/wiki/Search-Filter/_edit#search-filter)
2. [Dropdown Filters](https://github.com/sitechtimes/anime-frontend/wiki/Search-Filter/_edit#dropdown-filters)
3. [`sort` Dropdown Filter](https://github.com/sitechtimes/anime-frontend/wiki/Search-Filter/_edit#sort-dropdown-filter)
 
### Search Filter
```javascript
if (text.value.length > 0) {
    ...
} else {
    searchResult.push(...userStore.allAnime);
}
```

If the search bar is empty when user searches for an anime, it would push all the available anime to `searchResult`. 

```javascript
userStore.allAnime.filter((anime: animeRest) => {
    const animeWords = anime.anime_name.toLowerCase().split(" ");
	if (text.value.slice(-1) == " ") {
            text.value = text.value.slice(0, -1);
	}
	const textResults = text.value.toLocaleLowerCase().split(" ");
	for (let i = 0; i < animeWords.length; i++) {
	    if (animeWords[i].startsWith(textResults[0])) {
		if (textResults.length == 1) {
		    searchResult.push(anime);
		} else {
		    textResults.forEach((word: string) => {
			if (animeWords[i + 1] != undefined) {
			    if (animeWords[i + 1].startsWith(word)) {
				searchResult.push(anime);
			    }
			}
		});
  	    }
	}
    }
});
```
This is the same search algorithm as the navigation search bar. Refer to [Anime Search Bar](https://github.com/sitechtimes/anime-frontend/wiki/Anime-Search-Bar) for reference and more info. 

### Dropdown Filters

```javascript
searchResult.forEach((anime: animeRest) => {
    ...
});
```
The dropdown filters go through each of the anime in `searchResult`.

The variable `animeGenre` is an array of all the genre the anime classify as. `hasGenre` tells if the anime includes the genre the user selected in the dropdown filter. 

The anime's season, year, status, and type, is stored in `animeSeason`, `animeYear`, `animeStatus`, and `animeType` respectfully. 

```javascript
animeGenre.forEach((genre: string) => {
    if (genre == media_genre.value) {
	if (!newFilterAnime.includes(anime)) {
	    hasGenre.value = true;
	}
    }
});
```

For each genre the anime has, it checks to see if the anime genre matches the genre the user selected. 

```javascript
if (!newFilterAnime.includes(anime)) {
    ...
}
```

If yes, then it updates the `hasGenre` to `true` if the anime isn't in `newFilterAnime`. It ensures there aren’t duplicate anime’s in the `newFilterAnime`.

```javascript
if (
    (animeSeason.value == media_season.value ||      media_season.value == "") &&
    (animeYear.value == media_year.value || media_year.value == "") &&
    (animeStatus == media_status.value || media_status.value == "") &&
    (animeType == media_type.value || media_type.value == "") &&
    (hasGenre.value || media_genre.value == "")
) {
    if (!newFilterAnime.includes(anime)) {
        newFilterAnime.push(anime);
    }
}
```
This filters the anime by checking the conditions if it matches the dropdown filter option the user selected. It uses the `||`, the logical OR operator, because we  want to push the anime to `newFilterAnime` if the user selected one of the options in that particular dropdown filter or if the user hasn’t selected a value. 

### `sort` Dropdown Filter

`sort` has `Release Date`, `Name A-Z`, `Number of Episodes`, and `Highest Rated` as the dropdown options. 

* Release Date 
  * Uses the array method `sort` to sort the anime from the **most recent** release date to the **oldest** release date. If the anime.season is `null`, then it is set to `"0 0"`, the lowest value. 

* Name A-Z
  * Uses the array method `sort` to sort the anime alphabetically. 
  * > `aa` will be first then `ab`, then `ba`, then `cd`

* Number of Episodes
  * Uses the array method `sort` to sort the anime from the **highest** episode count to the **lowest** episode count.
 
* Highest Rated
  * Uses the array method `sort` to sort the anime from the **highest** rating to the **lowest** rating.


