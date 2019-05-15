//Internal Vs External
ob_start();
	unset($ipShared);
	unset($ipSharedExploded);
	unset($status);
	unset($ipProxy);
//If site is through a proxy use these
//$ipShared = getenv('HTTP_X_FORWARDED_FOR');
//$ipSharedExploded= array_shift(explode(",",getenv('HTTP_X_FORWARDED_FOR')));

$ipProxy = $_SERVER['REMOTE_ADDR'];

if(preg_match("/IPADDRESS/" , $ipProxy)) {
	$status = "Internal";
	$cookie_name = "Internal";
	$cookie_value = "1";
	

} 
elseif(preg_match("IPADDRESS" , $ipProxy)){
	$status = "Internal";	
	$cookie_name = "Internal";
	$cookie_value = "1";
}
else {
	$status = "External";
	}	
setcookie($cookie_name, $cookie_value, time() + (86400 * 30), "/"); // 86400 = 1 day
ob_end_flush();


//Display The Cookies and register as shortcode - for testing purposes	
function get_cookies( $paras = '', $content = '' ) {
    if ( strtolower( $paras[ 0 ] ) == 'novalue' ) { $novalue = true; } else { $novalue = false; }
    if ( $content == '' ) { $seperator = ' : '; } else { $seperator = $content; }
    $cookie = $_COOKIE;
    ksort( $cookie );
    $content = "<ul>";
    foreach ( $cookie as $key => $val ) {
        $content .= '<li>' . $key;
        if ( !$novalue ) { $content .= $seperator . $val; }
        $content .= "</li>";
    }
    $content .= "</ul>";
    return do_shortcode( $content );
}
add_shortcode( 'cookies', 'get_cookies' );


