## Components

The user can use the forward and backward buttons or the text input to change the page. 

***

## `pagenation()`

```javascript 
function pagenation(direction: number) {
    if (direction == 0) {
        if (userStore.pageNumber != 1) {
	    pageLeftIndicator.value = true;
	    pageRightIndicator.value = true;
	    startPageIndex.value -=  animePerPage.value;
	    endPageIndex.value -= animePerPage.value;
	    userStore.pageNumber -= 1;
	}
    } else if (direction == 1) {
	if (userStore.pageNumber != totalPage.value) {
	    pageLeftIndicator.value = true;
	    pageRightIndicator.value = true;
	    startPageIndex.value += animePerPage.value;
	    endPageIndex.value += animePerPage.value;
	    userStore.pageNumber += 1;
        }
    }
    pageExistIndicator();
    pageFilteredAnime.value = userStore.filterAnime.slice(startPageIndex.value, endPageIndex.value);
}
```

The function takes either `0` or `1`. `0` is to go back a page and `1` is to go forward a page. 

***

## Page Input

```javascript
function selectPage(num: number) {
    startPageIndex.value = num * animePerPage.value - animePerPage.value + 1;
    endPageIndex.value = num * animePerPage.value + 1;

    const filterAnimeArr = filter();
    userStore.filterAnime = filterAnimeArr;

    pageFilteredAnime.value =   filterAnimeArr.slice(startPageIndex.value, endPageIndex.value);
}
```

The function `selectPage` takes the page number the user wants to go as the parameter. It calculates the start and end index. 
 