Welcome to the fdi-swift wiki!

For now, we'll just add some information about getting started as a dev :)

# Developer Notes

Want to make your own website? Here are some notes that may help you get started.

## Running locally

To get the site running locally on your machine, just follow these simple steps:

1. `git clone https://github.com/Beamanator/fdi-swift.git`
1. `npm install`
1. `npm start`

## Environment Variables

Note: find your sheets api key & client id on https://console.developers.google.com/

-   REACT_APP_API_KEY: (follow [this guide](https://developers.google.com/sheets/api/quickstart/js#step_1_turn_on_the))
-   REACT_APP_CLIENT_ID: (follow [this guide](https://developers.google.com/sheets/api/quickstart/js#step_1_turn_on_the))
-   REACT_APP_PUB_SHEET_ID: (url to be inserted into `iframe` when embedding sheets into websites)