# IPC

All things related to the IPC layer.

More information about Electron's IPC:
 - [ipcMain](https://electronjs.org/docs/api/ipc-main)
 - [ipcRenderer](https://electronjs.org/docs/api/ipc-renderer)

## Back-end

All IPC events are handled by `router` modules, with each category of event having it's own module (user-related events go to the userRouter, etc.). Each route within the router forwards the event to it's controller (userRouter => userController).

All routes have the following structure:

```js
ipcMain.on(eventType, (event, ?payload, ?rest) => {
  Controller.handler({
    handleSuccess: ?payload => event.sender.send(eventSuccessType, ?payload),
    ?handleError: ?payload => event.sender.send(eventSuccessType, ?payload),
    ?handleMessage: message => event.sender.send(MESSAGE, message)
  }, ?payload, ?rest);
});
```

All routes should handle their own `eventType`, i.e. `PENDING READ IMAGE` should return `SUCCESS READ IMAGE` or `ERROR READ IMAGE`.

## Front-end

All IPC events are caught in React hooks. More information about hooks:
 - [Introducing Hooks - React](https://reactjs.org/docs/hooks-intro.html)
 - [Hooks at a Glance - React](https://reactjs.org/docs/hooks-overview.html)
 - [Hooks API Reference - React](https://reactjs.org/docs/hooks-reference.html)
