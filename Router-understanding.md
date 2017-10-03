When you do a request in your browser to, for instance : http://yourSite.com/controller/action/param1/param2, it means that system will call "action" public method in ControllerController class. At the same time param1/param2 will be as the arguments of the method.

```
export class ControllerController extends AppController {
    public action(param1, param2) {
	// method's code here...
    }
}
```
For example:
http://yourSite.com/shop/view/iphone-x/32

```
export class ShopController extends AppController {
    public view(model, volume) {
	// method's code here...
        console.log(model); //iphone-x
        console.log(volume); //32
    }
}
```

If you need some custom routing just use 
`src/ts/config/routes.ts`
when you could set your some route to any controller and action

```
const routes = [
	{
		path: '/foo/bar',
		controller: 'foo',
		action: 'bar'
	}
];
```