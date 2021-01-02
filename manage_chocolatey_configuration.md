### manage_chocolatey_configuration
manage_chocolatey_configuration is a custom resource located at ./resources/manage_chocolatey_configuration.rb in the manage_chocolatey cookbook.

The resource has default settings defined that will automatically attempt to apply the configuration defined in the attributes of the cookbook.

In effect that means that this : 
```ruby
manage_chocolatey_configuration 'magic'
```
Will have the same effect as this :

```ruby
manage_chocolatey_configuration 'magic' do
  enable_features true
  disable_features true
  configure_settings true
  configure_sources true
end
```

The name of the resource is required, but can be anything within reason.<br/>

For example, this is perfectly acceptable :
```ruby
manage_chocolatey_configuration 'lolpants'
```
Have fun with it.

## enable_features
When enable_features is set to true, the cookbook will attempt to enable each of the settings defined in the `['manage_chocolatey']['enabled_features']` attribute.<br/>
For example : 
```ruby
default['manage_chocolatey']['enabled_features'] = [
  'checksumFiles',
  'autoUninstaller',
  'allowGlobalConfirmation',
  'powershellHost'
]
```

## disabled_features
When disabled_features is set to true, the cookbook will attempt to disable each of the settings defined in the `['manage_chocolatey']['disabled_features']` attribute.<br/>
For example : 
```ruby
default['manage_chocolatey']['disabled_features'] = [
  'exitOnRebootDetected',
  'failOnAutoUninstaller',
  'failOnStandardError',
  'allowEmptyChecksums'
]
```

## configure_settings
When config_settings is set to true, the cookbook will attempt to apply each of the settings defined in the `['manage_chocolatey']['config_settings']` attribute.<br/>
For example : 
```ruby
default['manage_chocolatey']['config_settings'] => [
  {
    'name' => 'commandExecutionTimeoutSeconds',
    'value' => '14400'
  },
]
```

## configure_sources
When configure_sources is set to true, the cookbook will attempt to add the source(s) defined in then `['manage_chocolatey']['sources']` attribute.<br/>
For example : 
```ruby
default['manage_chocolatey']['sources'] => [
  {
    'source_name' => 'example_source',
    'source_url' => 'https://example_source.com',
    'admin_only' => false,
    'allow_self_service' => false
  },
]
```

## Applying properties selectively
One advantage of declaring properties for the resource is that it becomes possible to do so conditionally.<br/>
So, for example one could do something like this : 

```ruby
manage_features =
  case node['chef_packages']['chef']['version']
  when 15.1..inf
    true
  else
    false
  end

manage_chocolatey_configuration 'magic' do
  enable_features manage_features
  disable_features manage_features
  configure_settings true
  configure_sources true
end
```

This would prevent the chocolatey_feature resource from being called (this feature was introduced in Chef Client version 15.1)