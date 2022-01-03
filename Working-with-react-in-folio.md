React is used for administrating atoms. All react files are stored in the `react` subfolder. Folio controls react via `yarn` as a regular SPA. Folio doesn't use webpacker or similiar but expects you to build a dist version which is then included in the git repo as a regular asset.

## Developing react parts in folio

To run the react server:

```
cd react; yarn start
```

When editing files, you should also run the linter via `yarn standard` and tests via `yarn test`.

For rails to use the live react version, set the `REACT_DEV` env variable, i.e. run server with:

```
REACT_DEV=1 rails s
```

## Building a react version

Once you're happy with the changes, you need to manually build the react SPA by running the `yarn build` command, which creates a dist version of the react SPA and copies the dist file to `app/assets/*/folio/console/react.*`.

```
cd react; yarn build
```