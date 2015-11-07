The theme pattern library is based on a componentised version of _s. This was a fork that occurred earlier in 2015. 

Structure:
- assets
- assets/js
- assets/stylesheets/layout : .scss files that apply to site or widget layout (this may split into content/sidebar.
- assets/stylesheets/shared : .scss files that apply across entire theme such as forms, reset and mixing. 

It’s worth noting a lot more is merged than is in _s into single files.
assets/stylesheets/variables : this is a key difference but something we need for themes and types. These are variables used globally like colors and typography.
components : each component has it’s own folder with the .php and .scss file of the same name. For example top-navigation/ top-navigation.php and top-navigation.scss. Some may just have .scss, some may also have variables.

- inc (as _s)
- languages (as_s)
- main files as were
- adds in searchform.php

Find out more here: https://themedevp2.wordpress.com/2015/06/09/component_s/