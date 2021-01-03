### Attributes
- Open the default.rb file in the attributes folder
- Edit the following attributes to define the packages that will be managed
  - `['manage_chocolatey']['installs']`
  - `['manage_chocolatey']['updates']`
  - `['manage_chocolatey']['managed_updates']`
  - `['manage_chocolatey']['safe_updates']`
- If you are hosting your own Chocolatey packages, edit the following attributes
  - `['manage_chocolatey']['private_feed']`
  - `['manage_chocolatey']['sources']`
  - `['manage_chocolatey']['disable_public_feed']`
- Define the Chocolatey configuration for your devices by editing the following attributes
  - `['manage_chocolatey']['enabled_features']`
  - `['manage_chocolatey']['disabled_features']`
  - `['manage_chocolatey']['config_settings']`
- Verify the settings for the Chocolatey cookbook are appropriate for your use case.<br/>
The defaults will not automatically update Chocolatey when a new version is available.<br/>
### Recipes
- Open the default.rb file in the recipes folder
- Read the documentation for the manage_chocolatey_configuration and manage_chocolatey_packages resources
- Make any changes required, or proceed with the defaults (all package types and configuration types will be managed)
- If you have packages that will only be installed on some devices, add those packages to the appropriate attribute. For example :
```ruby
if node['kernel']['product_type'] == 'Workstation'
  windows10_installs = [
    '7zip',
    'putty',
    'vlc',
  ]

  windows10_installs.each do |name|
    node.default['manage_chocolatey']['installs'] << name
  end
end
```
This will add several packages to Windows 10 devices, but not Servers (as detected by ohai).<br/>
To take advantage of this, the attributes you define should contain the packages that are managed on all nodes.<br/>
Packages that are managed based on conditionals should come from recipes.<br/>
It is also acceptable to add additional attributes and refer to those. For example, add the following to the attributes :
```ruby
default['manage_chocolatey'] = {
  'windows10_installs' => [
    '7zip',
    'putty',
    'vlc',
  ],
```
Then loop through it in the recipe :
```ruby
node['manage_chocolatey']['windows10_installs'].each do |name|
    node.default['manage_chocolatey']['installs'] << name
  end
```