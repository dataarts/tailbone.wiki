# Using Yeoman and Tailbone

Adding appengine config startup and background tasks to the Gruntfile.js

TODO

```javascript
bgShell: {
      websocket: {
        cmd: 'python ./tailbone/tailbone/mesh/websocket.py -p 9001 > /dev/null 2>&1',
        bg: true
      },
      tailbone: {
        cmd: 'dev_appserver.py --port 8080 tailbone/ 2>&1 |egrep "^(WARNING|ERROR|CRITICAL)"',
        bg: true
      },
      tailboneWaitHack: {
        cmd: 'sleep 3',
      },
      appCfgUpdateWithFolderHack: {
        cmd: 'mv app app.tmp; mv dist app; appcfg.py update tailbone; mv app dist; mv app.tmp app'
      }
    },
```