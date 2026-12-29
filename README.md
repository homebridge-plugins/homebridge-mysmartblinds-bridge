<p align="center">
  <a href="https://github.com/homebridge/plugins/wiki/Certified-by-Homebridge"><img alt="Homebridge MySmartBlinds Bridge" src="https://raw.githubusercontent.com/homebridge-plugins/homebridge-mysmartblinds-bridge/master/branding/Homebridge_x_MySmartBlinds.png" width="500px"></a>
</p>

# homebridge-mysmartblinds-bridge
[![mit license](https://badgen.net/badge/license/MIT/red)](https://github.com/homebridge-plugins/homebridge-mysmartblinds-bridge/blob/master/LICENSE)
[![npm](https://badgen.net/npm/v/homebridge-mysmartblinds-bridge)](https://www.npmjs.com/package/homebridge-mysmartblinds-bridge)
[![npm](https://badgen.net/npm/dt/homebridge-mysmartblinds-bridge)](https://www.npmjs.com/package/homebridge-mysmartblinds-bridge)
[![certified-by-homebridge](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/homebridge/plugins/latest/assets/badges/homebridge-mysmartblinds-bridge.json&style=flat)](https://github.com/homebridge/plugins/wiki/Certified-by-Homebridge)

[Homebridge](https://github.com/homebridge/homebridge) plugin that communicates with MySmartBlinds through the [MySmartBlinds Smart Bridge](https://www.tiltsmarthome.com/products/smart-hub?variant=31506970148929).  
Configure your blinds and bridge with the official iOS or Android app first to use this Homebridge plugin.

This plugin is not affiliated with the MySmartBlinds product.

## Features
1. Uses bridge to auto-detect all blinds setup in the MySmartBlinds app, no need to specify each blind
2. Supports blind percentages
3. Shows battery level for each blind (updated only when the blind is open/closed)
4. Issues a low-battery indicator if the battery is below 20%
5. Logging (via Homebridge) of all actions done
6. Blinds can close down or up (via a config option)
7. Polling so that blinds update if changed outside HomeKit

## Notes
1. Use the 'MySmartBlinds' app to calibrate a blind if it is not opening perfectly straight
2. If switching to `closeUp` it's best to Open all blinds first and then restart Homebridge
3. If you see duplicate blinds, make sure to delete any 'disconnected'/invalid blinds within the iOS/Android app. (see [#23](https://github.com/homebridge-plugins/homebridge-mysmartblinds-bridge/issues/23#issuecomment-725165376))
4. Polling Interval will be ignored if the (auth0) API [Rate Limit Policy](https://auth0.com/docs/policies/rate-limit-policy) is reached

## Configuration
This easiest way to use this plugin is to use [homebridge-config-ui-x](https://www.npmjs.com/package/homebridge-config-ui-x).  
To configure manually, add to the `platforms` section of Homebridge's `config.json` after installing the plugin.

**Config:**
```json
{
  "platform": "MySmartBlindsBridge",
  "name": "MySmartBlindsBridge",
  "username": "<email address>",
  "password": "<password>"
}
```

| Field               | Description                                                                      |
|---------------------|----------------------------------------------------------------------------------|
| **platform**        | Must always be "MySmartBlindsBridge"                                             |
| **name**            | Best to set to "MySmartBlindsBridge"                                             |
| **username**        | MySmartBlinds app username (usually email address)                               |
| **password**        | MySmartBlinds app password                                                       |
| **closeUp**         | _(optional true/false, defaults to false)_ Blinds close in the upwards position  |
| **statusLog**       | _(optional true/false, defaults to false)_ logs position changes                 |
| **allowDebug**      | _(optional true/false, defaults to false)_ Outputs a lot of debug info to stdout |
| **pollingInterval** | _(optional)_ Polling Interval (in minutes)                                       |

## Testing
Use `npx homebridge-mysmartblinds-bridge` to test your credentials.

## Code credits
[ianlevesque/smartblinds-client](https://github.com/ianlevesque/smartblinds-client) - used to understand mysmartblinds bridge API  
[Nicnl/homebridge-minimal-http-blinds](https://github.com/Nicnl/homebridge-minimal-http-blinds) - used as an example of blind accessory  
[crashtestoz/homebridge-http-window-blinds](https://github.com/crashtestoz/homebridge-http-window-blinds) - also used as an example of blind accessory
[homebridge/homebridge-plugin-template](https://github.com/homebridge/homebridge-plugin-template) - v2.0 rewrite based on this template
