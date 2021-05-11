# General technical notes

This page gather some helpful information for developers.

## Dev Environment

It is recommended to use **Node v14+** and **npm v7** to work on this project.

## Framework

The platform is a Single Page App built with [Vue 3](https://v3.vuejs.org/) framework.

It makes heavy use of both the [Composition API](https://v3.vuejs.org/guide/composition-api-introduction.html#introduction)
and the [Reactivity API](https://v3.vuejs.org/guide/reactivity.html#reactivity-in-depth).

We also use [Vue Router v4](https://next.router.vuejs.org/) for app routing
and [Vue i18n v9](https://vue-i18n.intlify.dev/) to manage internationalization.

## Dependencies

> Here is a list of noticeable dependencies, you should refer to the `package.json` file
> to see the full list of dependencies and their versions.

#### OIDC Client

The [oidc-client](https://github.com/IdentityModel/oidc-client-js) package is used to manage authentication.

It handle all the logic for [OAuth 2.0](https://oauth.net/2/) authentication process
with [Open ID Connect](https://openid.net/connect/).

#### Uppy

File upload is currently handled with [Uppy](https://uppy.io/).

More specifically we use [@uppy/core](https://www.npmjs.com/package/@uppy/core)
and [@uppy/xhr-upload](https://www.npmjs.com/package/@uppy/xhr-upload) packages.

#### Mapbox

[Mapbox](https://www.mapbox.com/) is the tool we use to handle maps and location on the platform.

More specifically we use [mapbox-gl](https://www.npmjs.com/package/mapbox-gl) package to render maps.
