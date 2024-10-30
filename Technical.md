# Programmatic DropBox File Access

1. When public share link is referenced by browsers fetch api to get csv file from DropBox the browser gives CORS error and request is rejected. However, if dl.dropboxusercontent.com replaces the www.dropbox.com in a share url e.g.:
If

`https://www.dropbox.com/scl/fi/1ls2txjhf6y1yqeab37i9/timeline-multiplayer-09302024.csv?rlkey=3opuazpyvp606md15pnjaxm3q&st=dvi2kwwd&dl=0`

becomes

`https://dl.dropboxusercontent.com/scl/fi/1ls2txjhf6y1yqeab37i9/timeline-multiplayer-09302024.csv?rlkey=3opuazpyvp606md15pnjaxm3q&st=dvi2kwwd&dl=0`

then CORS error goes away. References: [Direct Download on "/scl" Links is Solved](https://www.dropboxforum.com/t5/View-download-and-export/Shared-Link-quot-scl-quot-to-quot-s-quot/m-p/695266/highlight/true#M49151), [CORS request](https://www.dropboxforum.com/t5/Dropbox-API-Support-Feedback/CORS-request/m-p/190724/highlight/true#M8232)

2. Another solution to the problem is to use DropBox API using a bearer token. However, sharing a personal token is an issue, especially within the source code even for testing purposes. Create an app first at https://www.dropbox.com/developers/apps then use Generate token.
```js
const files = [
  '/mteam-dashboard-data/timeline-multiplayer-06102024.csv',
  '/mteam-dashboard-data/timeline-multiplayer-08052024.csv',
  '/mteam-dashboard-data/timeline-multiplayer-09182024.csv',
  '/mteam-dashboard-data/timeline-multiplayer-09302024.csv'
];

const apiUrl = 'https://content.dropboxapi.com/2/files/download';
const headers = {
  'Authorization': 'Bearer sl.u.AFTdu24CrFZES5scwnrapFV1kSN0ai7l2lj4z83FNRmW1ei1z-X3PsBOsASwsIphFwq7od6SqKaM60y09QImGGpeqqpPPaW2nukN4BmKicfaNnD0un184vTdzgOBKO_9g9cmSLV9ISidmQTnswpD5UBUZoVK7TGDUhgrm-r_usEGmOpmqwiSIs88A6hdsUuEknQj3-Gm_B65I-Zjond1NsbbfKpo6GRhvmZh4aTSJ2IOD3fFmn0tcoMOwAVE7wm1M-AYuGIYYgu_tGPJalr93aCJ3UnTHBsOucEwa_-EhR_8WmmLNC_Ag-FqvGNfm5A3z0HXuII3XAZyQea_xcfih0sSRABqE-jeBlss3y0ZrGYN5t4FiSxB0G41fRtoJl4T45HFWKmOzhc73ROp5cGmuS40G5xJKfTNXwTymgS4HHLTVxozqA7HQUNO3Ntb5yK47HIEFNk7DCLUqqRUY5_Hsc1ob1581S1x84AgEDc2P-RhU_hGPdY1cMlpIpwIzcD8wZA6VgBPPJTc-whU4XI3juYQPijxZmMmDOracS_1q9dNg4_jTnXhcXSB8pz4_SYslbal8YK4WID4-IKs0diJ68mue8bSBQTSYRxiEiyDHPx5e6kreX8HwpP6apPtIKEbk8hnVZchh4u3DylbRnYmeyN9VH_uacGEF1mVn410Rvm9bec50jyT2OXGBwzHTLgnIWqLr69a-TGChXzgDpS_XuNdqZ4CgNOY3O5TsDx32bS9rAAzgb7TNUxWlTu7-8b2njE-UN-BewlDdnWYcGVoPUV3SgajhFwaJ1t6R-HyY8bkBqmwexvZiLzpcOtzYPY0wLFHsd__zIRN8ohbBVVy0aJNt09pDLIH8kKFqhhsdkIsHVv9vM97-_90HC630t8eD3YQL1tQ7fFEV_aPpQ7kuTu6rqhtcMPdZGLXht3C3Rj-nRYHCpYW5KTeRCz2-DJRBEDDEZKN9aqLn3YBpvV5tpb3fRTVPnBFrDG7DyWo7Cx_YeEAmi3V6aRvRO_ELVWuwSm8QvZCh1p7CE4Edh-pPxxmJRXXTrcniOajILV0TFzQvkXV08bTsBl-vIyg1Snz2bVtwdBgDsqPL-5xFDjUpeZmQUmn_G62pNlBy76LlWsSjbrzMFvlGQBt533-3fJAyEud9TyjzBO4rywmZo0rmAb0La5y7pAE48Nmp2uOj1_1nTVXwaQVrrOZSjgfpbz4ZRU2kVPfJlhwlSqwDus7OpZV4S8yz6X9OSmTlFK4UMYiIF3f6QdQp8KRwJwoWty16WrIGo9EXKoohi1SAKq1lZUEmlh8zZAOB1o3gzGInu-ZIA',
  'Dropbox-API-Arg': JSON.stringify({
    path: files[3]
  })
};
useEffect(() => {
      fetch(apiUrl, {
        method: 'POST',
        headers: headers
      })
        .then(response => response.text())
        .then(csvData => {
          parseCsvData(
            csvData,
            (actionsScatterData, errorsScatterData, compressionLines, layoutConfig, stageErrorImages) => {
              parsedDataRef.current = {
                actionsScatterData,
                errorsScatterData,
                compressionLines,
                layoutConfig,
                stageErrorImages
              };
              setActionsLayout(layoutConfig);
              setStageErrorImages(stageErrorImages);
              updateActionsData(actionsScatterData, errorsScatterData, layoutConfig, compressionLines, selectedMarkers, stageErrorImages);
            }
          );
        })
        .catch(error => console.error(error));
```
