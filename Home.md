## What does this cookbook do?

This cookbook serves as an example or a starting point. It is not expected that anyone would use the cookbook 'as is' in anything other than a lab setting.<br/>

The first thing a user of this cookbook should do is create a copy of the repo, or import the cookbook into their own Chef repo<br/>
They can then ensure that attributes and resources are set up correctly for their own requirements.

## What does the cookbook NOT do?

The cookbook does not currently configure any settings that are only available in the licensed edition.<br/>
The cookbook does not currently configure ChocolateyGUI.

## Other Considerations

This example cookbook installs software from the Chocolatey public feed.<br/>
It is NOT recommended that organisations use the public feed ([More Information](https://docs.chocolatey.org/en-us/community-repository/community-packages-disclaimer)).<br/>
There are many options for hosting your own Chocolatey packages, but that discussion is outside the scope of this article.

The cookbook is set up to be tested using Chef Zero using either Azure Pipelines or Github Actions.<br/>
The cookbook may also be extended to support Test Kitchen or other CI providers in future.

There may be changes required when using the cookbook with a Chef Server.

