
Subscription Example

![image](https://github.com/payment-gateways/paypal-sdk/assets/5879790/c90d327b-c6a7-4bdd-b4d1-736b0f6f3d12)

```php
$service = new CatalogProductsApi($this->baseUri);
$service->setCredentials('username','password');

$product = new StoreProductRequest('Product Name - Service', ProductType::SERVICE);
$product->setProductDescription('Service for ...')
    ->setProductCategory(ProductCategory::SOFTWARE)
    ->setImageUrl('https://example.com/service.jpg')
    ->setHomeUrl('https://example.com');

$response = $service->createProduct($product);
$json = $response->toArray();

$productId = $json['id'];

$service = new BillingPlansApi($this->baseUri);
$service->setCredentials('username', 'password');

$billingCycleSet = new BillingCycleSet();

// create a trial for 1 month, so the first month user pays 5 CAD
$frequency = new Frequency(IntervalUnit::MONTH, 1);
$pricingSchema = new PricingSchema(new Money(CurrencyCode::CANADIAN_DOLLAR, '5'));
$trial = new TrialBillingCycle($frequency, $pricingSchema);
$billingCycleSet->addBillingCycle($trial);

//Regular billing will be 7 CAD/month, 12 cycles which mean 12 months
$frequency = new Frequency(IntervalUnit::MONTH, 12);
$pricingSchema = new PricingSchema(new Money(CurrencyCode::CANADIAN_DOLLAR, '7'));
$billingCycle = new RegularBillingCycle($frequency, $pricingSchema);
$billingCycleSet->addBillingCycle($billingCycle);

$plan = new StorePlanRequest($productId, 'New Plan - Basic Monthly', $billingCycleSet);

$response = $service->createPlan($plan);
$planId = $response->toArray()['id'];

$service = new SubscriptionsApi($this->baseUri);
$service->setCredentials('username', 'password');

$subscriptionRequest = new StoreSubscriptionRequest($planId);
$applicationContext = new ApplicationContext('http://example.com/return-url', 'http://example.com/cancel-url');
$subscriptionRequest->setApplicationContext($applicationContext);
$response = $service->createSubscription($subscriptionRequest);
$json = $response->toArray();
```


Welcome to the paypal-sdk wiki!
