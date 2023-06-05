## Search Algorithem

This function exists on the search bar in the navigation bar and part of the mini search bar on `animeSearch` page. The search bar algorithm in the navigation search bar called `searchAnime`, is run on every keyup in the search input. Pressing enter will bring the user to the `animeSearch` page. The mini search bar in the `animeSearch` page only runs when the user press **Enter** or selects one of the dropdown filters value.


```javascript
    if (text.slice(-1) == " ") {
        text = text.slice(0, -1);
    }
```
This would remove the **one** space from the search value if the user added a space to the end of his or her search

```javascript
for (let i = 0; i < animeWords.length; i++) {
    if (animeWords[i].startsWith(textResults[0])) {
        ...
    }
}
```

It loops through each word in the name of each anime for all the anime. It then checks to see if any words in that particular anime start with the first word in the search input. The reason for this is to allow the user to search for any anime without typing the full name of the anime from the beginning.
> The user could type `acad`, `hero`, `hero aca`, to search for the anime **_My Hero Academia_**

> Typing `jutsu` wouldn't work if the user wants to search for **_Jujutsu Kaisen_**

```javascript
if (textResults.length == 1) {
    searchResult.push(anime);
}
```
Push the anime to `searchResult` if the search has only one word.

```javascript
textResults.forEach((word: string) => {
    if (animeWords[i + 1] != undefined) {
        if (animeWords[i + 1].startsWith(word)) {
            searchResult.push(anime);
        }
    }
});
```

Check if the rest of the search words match the rest of the anime's name if the search input contains more than one word. 
> Typing `demon slayer` would add **_Demon Slayer: Kimetsu no Yaiba_** to the `searchResult` array but `demon slaying` wouldn't.

***
## 