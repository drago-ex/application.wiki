## Register extension
```yaml
## in presenter use inject
extensions:
	- Drago\Application\UI\FactoryExtension
```

## Use in presenter or contorl
```php
$form = $this->factory->create();
```
