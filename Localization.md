# Localization

You can change the default strings used throughout the player by localization object to the settings when it initializes

```javascript
manywho.settings.initialize({
    adminTenantId: ManyWhoConstants.MANYWHO_ADMIN_TENANT_ID,
    playerUrl: [ location.protocol, '//', location.host, location.pathname ].join(''),
    joinUrl: [ location.protocol, '//', location.host, location.pathname ].join(''),
    localization: {
        initializing: 'initializing',
        executing: 'executing',
        loading: 'loading',
        navigating: 'navigating',
        syncing: 'syncing',
        joining: 'joining',
        sending: 'sending',
        returnToParent: 'returning to parent'
    }
});
```