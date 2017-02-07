I have seen this issue when connecting to centos (reported on fedora 21 and ubuntu 16 as well) via TigerVNC viewer. The solution in case of Centos/Fedora is to add below rule to /etc/polkit-1/rules.d file. See [here](https://bugzilla.redhat.com/show_bug.cgi?id=1149893)

```
polkit.addRule(function(action, subject) {
   if ((action.id == "org.freedesktop.color-manager.create-device" ||
        action.id == "org.freedesktop.color-manager.create-profile" ||
        action.id == "org.freedesktop.color-manager.delete-device" ||
        action.id == "org.freedesktop.color-manager.delete-profile" ||
        action.id == "org.freedesktop.color-manager.modify-device" ||
        action.id == "org.freedesktop.color-manager.modify-profile") &&
       subject.isInGroup("nwra")) {
      return polkit.Result.YES;
   }
});
```

For ubuntu, similar rule is added to file /etc/polkit-1/localauthority.conf.d/02-allow-colord.conf See [here](https://github.com/TurboVNC/turbovnc/issues/47)