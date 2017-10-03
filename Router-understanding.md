When you do a request in your browser to, for instance : http://yourSite.com/controller/action/param1/param2, it means that system will call "action" public method in ControllerController class. At the same time

```
export class ControllerController extends AppController {
    public action(param1, param2) {
	// method's code here...
    }
}
```