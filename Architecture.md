The ManyWho UI framework consists (mostly) of 2 types of script files: Components and Services.

## Components

Components determine what should be rendered for a given piece of metadata, for example a metadata item with a `componentType` of `Table` will
be rendered using the table component.

Generally customizations will be made in existing components or by implementing new components. More information on custom components 
can be found [here](https://github.com/manywho/ManyWho_HTML5_Players2/wiki/Custom%20Components) 

## Services

The various services handle everything not directly related to rendering components i.e. parsing metadata sent from ManyWho, sending data back 
to ManyWho, relatime collaboration, etc.

#### Ajax

Helpers for sending requests to ManyWho e.g. initialize, join, invoke, etc.

#### Authorization

Helpers for handling OAuth, SAMl, and regular Authorization.

#### Callbacks

Store for callbacks that should be executed when a certain response type is received e.g. `DONE`.

#### Collaboration

Wrapper of socket.io for sycing Flow state across multiple clients in realtime.

#### Component

Store for registering components into the framework, also some helpers with DOM interaction e.g. append the root Flow container DOM element.

#### Engine

The workhorse of the framework that brings together all the other services to perform the heavy lifting. If you need to progress or sync the Flow,
or re-render the UI look in here.

#### JSON

Helpers for constructing ajax request bodies.

#### Loader

The initial bootstrapper that injects the latest version of the UI assets.

#### Log

Wrapper for log-level.

#### Model

Store for the current state of the Flow received from ManyWho, metadata responses are parsed in here into a format that the various components can 
render. 

#### Settings

Store for the various settings in the framework. More info on the available settings can be found [here](https://github.com/manywho/ManyWho_HTML5_Players2/wiki/Settings)

#### Social

Request & response handling for the social feed.

#### State

Store for the current local state of the Flow. Changes made to the local state will be synced between clients but not back to ManyWho until the Flow 
is progressed or synced.

More information on the different types of state in the framework can be found [here](https://github.com/manywho/ManyWho_HTML5_Players2/wiki/Component%20State)

#### Styling

Store for registering & getting custom class names for each component type.

#### Theming

Handles applying custom themes at runtime. Supports the [Bootswatch](https://bootswatch.com/) themes.

### Utils

Various utils & helper functions.
