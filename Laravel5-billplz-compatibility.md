This package has been design & created to have minimal changes required for users to adapters from `Cyvelnet\Larave5-billplz`, if you are coming from the mentioned package, this is the right page to get you started.

#### Breaking changes

##### - API changes

In **Billplz v2**, the only parameters you need to pass to issue method closure is almost only recipient info and amount

``` php
\Billplz::issue(function ($bill) {
        $bill->to('name', 'email', 'mobile')
             ->amount(10);
             // collection_id, callback_url you have configured default values for these 2 parameters
});
```

But in **Billplz v3**, you have extra parameter `description`

``` php
\Billplz::issue(function ($bill) {
        $bill->to('name', 'email', 'mobile')
             ->amount(10);
             ->description('bill description');  // new required parameters in v3
});
```
> * metadata is no longer exists in v3 api, you are required to refactor them to remove the dependency.
  

##### - Response changes
You used to determine and retrieves api response from Billplz endpoint by doing as follow in `Cyvelnet/Laravel5-billplz`,

```php
    if($response->isSuccess())
    {
        $apiResponse = $response->getResponse();
    }else
    {
        $errorResponse = $response->getFailedReason();
    }
```

but now you have to do like this

```php
    if($response->isSuccess())      // for grammar you can use isSuccessful()
    {
        $apiResponse = $response->toArray();   // alternatively you can call toJson, getRawBillplzResponse($assoc = 'true or false')
    }
```
##### - Configuration changes

* Once you have installed the package, kindly backup your existing `billplz.php` in `config` directory
* Issue a `php artisan vendor:publish --provider="Cyvelnet\LaravelBillplz\LaravelBillplzServiceProvider` to get the new `billplz.php` publish to your configuration directory.
* Enjoy your Billplz v3