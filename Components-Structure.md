# Components Structure

## Overview

On this page we'll discuss the way components are oragnized in the Vue application.

Here is a simplified schema of the overall components structure:

[[/images/components-structure.png | Simplified component structure]]

Components can be grouped into 3 categories:

- **App Frame components:** the top level components that define the general app layout
  and contain views. These are: `App.vue` and `Layout.vue`.

- **View components:** define app views, they are attached to a specific app route.
  They reside into the `src/views/` directory.

- **Reusable components:** are all other components that can be used several times across the application.
  They reside into the `src/components/` directory.

## Views

An app view is defined by an app route.

Each view as an associated component in the `src/views/` directory.

Views are intended to hold global piece of state that they are responsible to render and to make it
flow down in their component tree via props.
Put it in other words: views should be stateful while other (reusable) components should be stateless
and only update by reacting to props change.

## Reusable Components

Reusable components are splitted into to sub-categories:

- **Generic components:** that are placed under the `generic/` folder.
  These components provide generic behavior/actions/styles and are not directly related to some business logic.
  Most of them are likely to be integrated into a design system or other external component library.

- **Specific components:** (or feature components) that live under `specific/` folder.
  Specific components are closely tied to some business feature and they are grouped according to
  the feature they belong to (e.g. `spaces`, `projects` or `users`).

Sometimes a set of components turns out to be highly dependent to each other.
This can be caused by either styling and/or behaviorial constraints.
In that case components are gathered into the same directory to keep their code in the same place.
