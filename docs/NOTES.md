# Notes

This document will hold all notes that I have taken when going through the RN course. Future me or (you the reader) can reference this doc if you ever wonder about something.

## App Config

> The official Expo docs for app config are right [here](https://docs.expo.dev/workflow/configuration/#using-typescript-for-configuration-appconfigts-instead-of-appconfigjs).

You have 3 choices to configure your application.

- app.json
- app.config.js
- app.config.ts

I would recommend using `app.config.ts` as it will give you strong type definitions to assist in preventing any build or runtime errors.

> [!CAUTION]
> Do not be fooled into leveraging some unofficial [schema](https://github.com/SchemaStore/schemastore/pull/4883/changes), [Expo PR#35770](https://github.com/expo/expo/pull/35770), [Expo Issue#40703](https://github.com/expo/expo/issues/40703) just so that you can use `app.json` as your config file. Just use the official typescript definitions if you want a with `app.config.ts`.

This project will not use the `app.config.ts` at first as it was generated with `--template blank` option to give a bare bones example.
