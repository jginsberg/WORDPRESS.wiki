**In main .php file for the plugin add the following script:**
****NOTE: If you use this on multiple sites you must change 'dd_remove_update_nag' with your plugins prefix**


***


add_filter('site_transient_update_plugins', 'dd_remove_update_nag');
function dd_remove_update_nag($value) {
 unset($value->response[ plugin_basename(__FILE__) ]);
 return $value;
}

