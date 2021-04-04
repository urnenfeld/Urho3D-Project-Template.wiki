# Pop-up messages
To display pop-up message call the following command

C++ and AngelScript:
```
VariantMap data;
data["Title"] = "Everything OK!";
data["Message"] = "Seems like everything is ok!";
SendEvent("ShowAlertMessage", data);
```