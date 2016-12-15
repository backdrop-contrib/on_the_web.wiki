If you would like to use plain anchor tags without image tags so that you can provide your own background images or style more easily with CSS, you will probably need to override theme_on_the_web_image(). Place the following code in the template.php file in your theme, and replace 'mytheme' with the name of your theme:
```
/**
 * Overrides theme_on_the_web_image().
 */
function mytheme_on_the_web_image($variables) {
  return $variables['service'];
}
```
If you would like to change the order in which the icons appear, you can implement hook_on_the_web_get_services_alter() in a custom module, and change the order of the items in the list that's returned.
```
/**
 * Alter the services returned by on_the_web_get_services().
 *
 * This alter function can be used to:
 * - Change the order of links in the list of services.
 * - Add additional services.
 *
 * @see on_the_web_get_services().
 */
function mymodule_on_the_web_get_services_alter(&$services) {
  // Pull out facebook.
  $face = $services['facebook'];
  // Remove facebook.
  unset($services['facebook']);
  // Put facebook at the begining.
  $services = array('facebook' => $face)+$services;

  // Add an additional service.
  $services['soundcloud'] = array('name' => 'SoundCloud');
}
```