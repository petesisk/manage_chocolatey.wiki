### manage_chocolatey_packages
manage_chocolatey_packages is a custom resource located at ./resources/manage_chocolatey_packages.rb in the manage_chocolatey cookbook.

This resources allows us to control the packages that chocolatey will install or update on a device.<br/>
The resource has defaults defined that will attempt to install packages based on various attributes

In effect that means that this : 
```ruby
manage_chocolatey_packages 'magic'
```
Will have the same effect as this :

```ruby
manage_chocolatey_packages 'magic' do
  installs true
  updates true
  managed_updates true
  safe_updates true
  ignore_failure false
end
```

The name of the resource is required, but can be anything within reason.<br/>

For example, this is perfectly acceptable :
```ruby
manage_chocolatey_packages 'lolpants'
```
Have fun with it.

## installs
Installs is a list of packages that will be installed by Chocolatey.<br/>
This list is defined in the `['manage_chocolatey']['installs']` attribute

For example : 
```ruby
default['manage_chocolatey']['installs'] = [
  'googlechrome',
  'dropbox'
]
```

## updates
Updates is a list of packages that will be updated by Chocolatey.<br/>
If the package is not already installed, it will be installed.<br/>
This list is defined in the `['manage_chocolatey']['updates']` attribute

For example : 
```ruby
default['manage_chocolatey']['updates'] = [
  '7zip',
  'vlc'
]
```

## managed_updates
Managed_updates is a list of packages that will be updated by Chocolatey, but only if the package is already installed<br/>
This list is defined in the `['manage_chocolatey']['managed_updates']` attribute<br/>

The resource runs a `clist.exe` command to create a list of the currently installed packages and populates the `choco_list` variable<br/>
The following guard is used : `only_if { choco_list.include?(name) }`

For example : 
```ruby
default['manage_chocolatey']['managed_updates'] = [
  'firefox',
  'git'
]
```

## safe_updates
Safe_updates is a list of packages that will be updated by Chocolatey.<br/>
This list is defined in the `['manage_chocolatey']['safe_updates']` attribute

The resource gathers a list of the currently running processes and populates the `process_list` variable.<br/>
Each package will only update if the `process_name` value is not currently running.<br/>
The following guard is used : `not_if { process_list.include?(safe_update['process_name']) }`<br/>

For example : 
```ruby
default['manage_chocolatey']['safe_updates'] = [
    {
      'package_name' => 'zoom',
      'process_name' => 'zoom'
    }
  ],
]
```

## ignore_failure
When the ignore_failure property is set to true, Chef will ignore failed package installations.<br/>
This means that a single failed package will not end the Chef run before other package installs can be completed.
