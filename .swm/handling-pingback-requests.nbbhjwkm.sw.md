---
title: Handling pingback requests
---
This document describes the flow for handling pingback requests, enabling external sites to notify this site when they link to its content. The flow receives a pingback request, validates and matches the target to a post, checks if pingbacks are allowed, and ensures the pingback is not duplicated. If successful, it fetches the source page, verifies the link, extracts context, and registers the pingback as a comment, with notifications sent to moderators and post authors as needed.

# Resolving and Validating Pingback Targets

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Receive pingback request: source and target URLs"] --> node2{"Is target URL part of this site?"}
    click node1 openCode "xmlrpc.php:1086:1093"
    node2 -->|"Yes"| node3{"Can target URL be matched to a post?"}
    click node2 openCode "xmlrpc.php:1101:1104"
    node2 -->|"No"| nodeEnd1["Reject: No link to this site"]
    click nodeEnd1 openCode "xmlrpc.php:1104:1104"
    node3 -->|"Yes"| node4{"Does post exist and allow pingbacks?"}
    click node3 openCode "xmlrpc.php:1110:1154"
    node3 -->|"No"| nodeEnd2["Reject: Target cannot be matched to a post"]
    click nodeEnd2 openCode "xmlrpc.php:1144:1154"
    node4 -->|"Yes"| node5{"Has source already pinged this post?"}
    click node4 openCode "xmlrpc.php:1156:1167"
    node4 -->|"No"| nodeEnd3["Reject: Post not found or pingbacks closed"]
    click nodeEnd3 openCode "xmlrpc.php:1154:1161"
    node5 -->|"No"| node6{"Does source page exist?"}
    click node5 openCode "xmlrpc.php:1163:1175"
    node5 -->|"Yes"| nodeEnd4["Reject: Pingback already registered"]
    click nodeEnd4 openCode "xmlrpc.php:1167:1167"
    node6 -->|"Yes"| node7["Analyze source page for link to target"]
    click node6 openCode "xmlrpc.php:1177:1195"
    node6 -->|"No"| nodeEnd5["Reject: Source page does not exist"]
    click nodeEnd5 openCode "xmlrpc.php:1175:1175"
    subgraph loop1["For each paragraph in source page"]
      node7 --> node8{"Is link to target found?"}
      click node8 openCode "xmlrpc.php:1196:1207"
      node8 -->|"Yes"| node9["Extract context and register pingback"]
      click node9 openCode "xmlrpc.php:1200:1232"
      node8 -->|"No"| nodeEnd6["Reject: Source does not link to target"]
      click nodeEnd6 openCode "xmlrpc.php:1210:1210"
    end
    node9 --> nodeEnd7["Success: Pingback registered"]
    click nodeEnd7 openCode "xmlrpc.php:1232:1233"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Receive pingback request: source and target <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken>"] --> node2{"Is target URL part of this site?"}
%%     click node1 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1086:1093"
%%     node2 -->|"Yes"| node3{"Can target URL be matched to a post?"}
%%     click node2 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1101:1104"
%%     node2 -->|"No"| nodeEnd1["Reject: No link to this site"]
%%     click nodeEnd1 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1104:1104"
%%     node3 -->|"Yes"| node4{"Does post exist and allow pingbacks?"}
%%     click node3 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1110:1154"
%%     node3 -->|"No"| nodeEnd2["Reject: Target cannot be matched to a post"]
%%     click nodeEnd2 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1144:1154"
%%     node4 -->|"Yes"| node5{"Has source already pinged this post?"}
%%     click node4 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1156:1167"
%%     node4 -->|"No"| nodeEnd3["Reject: Post not found or pingbacks closed"]
%%     click nodeEnd3 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1154:1161"
%%     node5 -->|"No"| node6{"Does source page exist?"}
%%     click node5 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1163:1175"
%%     node5 -->|"Yes"| nodeEnd4["Reject: Pingback already registered"]
%%     click nodeEnd4 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1167:1167"
%%     node6 -->|"Yes"| node7["Analyze source page for link to target"]
%%     click node6 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1177:1195"
%%     node6 -->|"No"| nodeEnd5["Reject: Source page does not exist"]
%%     click nodeEnd5 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1175:1175"
%%     subgraph loop1["For each paragraph in source page"]
%%       node7 --> node8{"Is link to target found?"}
%%       click node8 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1196:1207"
%%       node8 -->|"Yes"| node9["Extract context and register pingback"]
%%       click node9 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1200:1232"
%%       node8 -->|"No"| nodeEnd6["Reject: Source does not link to target"]
%%       click nodeEnd6 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1210:1210"
%%     end
%%     node9 --> nodeEnd7["Success: Pingback registered"]
%%     click nodeEnd7 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1232:1233"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:<SwmToken path="wp-includes/functions.php" pos="2546:6:6" line-data="		padding-bottom: 2px;">`2px`</SwmToken>;
```

<SwmSnippet path="/xmlrpc.php" line="1086">

---

In <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken>, we start by normalizing the input <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken> and checking if the target URL is actually part of this <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> site using <SwmToken path="xmlrpc.php" pos="1102:46:46" line-data="		$pos1 = strpos($pagelinkedto, str_replace(array(&#39;http://www.&#39;,&#39;http://&#39;,&#39;https://www.&#39;,&#39;https://&#39;), &#39;&#39;, get_settings(&#39;home&#39;)));">`get_settings`</SwmToken>('home'). If it passes, we need to figure out which post the pingback is for. That's why the next step is to call functions from <SwmPath>[wp-includes/functions.php](wp-includes/functions.php)</SwmPath>, specifically to resolve the post ID from the URL using several strategies, since <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken> can take many forms.

```hack
	function pingback_ping($args) {
		global $wpdb, $wp_version; 

		$this->escape($args);

		$pagelinkedfrom = $args[0];
		$pagelinkedto   = $args[1];

		$title = '';

		$pagelinkedfrom = str_replace('&amp;', '&', $pagelinkedfrom);
		$pagelinkedto   = preg_replace('#&([^amp\;])#is', '&amp;$1', $pagelinkedto);

		$error_code = -1;

		// Check if the page linked to is in our site
		$pos1 = strpos($pagelinkedto, str_replace(array('http://www.','http://','https://www.','https://'), '', get_settings('home')));
		if( !$pos1 )
	  		return new IXR_Error(0, 'Is there no link to us?');

		// let's find which post is linked to
		// FIXME: does url_to_postid() cover all these cases already?
		//        if so, then let's use it and drop the old code.
		$urltest = parse_url($pagelinkedto);
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/functions.php" line="303">

---

<SwmToken path="wp-includes/functions.php" pos="303:2:2" line-data="function get_settings($setting) {">`get_settings`</SwmToken> fetches a config value, first checking the cache, then the DB if needed. It normalizes certain <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken>, falls back to 'siteurl' if 'home' is empty, and applies filters before returning. This keeps config lookups fast and consistent.

```hack
function get_settings($setting) {
	global $wpdb;

	$value = wp_cache_get($setting, 'options');

	if ( false === $value ) {
		if ( defined('WP_INSTALLING') )
			$wpdb->hide_errors();
		$row = $wpdb->get_row("SELECT option_value FROM $wpdb->options WHERE option_name = '$setting' LIMIT 1");
		if ( defined('WP_INSTALLING') )
			$wpdb->show_errors();

		if( is_object( $row) ) { // Has to be get_row instead of get_var because of funkiness with 0, false, null values
			$value = $row->option_value;
			wp_cache_set($setting, $value, 'options');
		} else {
			return false;
		}
	}

	// If home is not set use siteurl.
	if ( 'home' == $setting && '' == $value )
		return get_settings('siteurl');

	if ( 'siteurl' == $setting || 'home' == $setting || 'category_base' == $setting )
		$value = preg_replace('|/+$|', '', $value);

	return apply_filters( 'option_' . $setting, maybe_unserialize($value) );
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="1110">

---

Back in <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken>, after getting the site config, we try to resolve the post ID from the target URL. First, we use <SwmToken path="xmlrpc.php" pos="1111:7:9" line-data="			$way = &#39;url_to_postid()&#39;;">`url_to_postid()`</SwmToken>, but if that fails, we fall back to parsing the path, query string, or fragment for a post ID or title. If none of these work, we bail with an error. This covers all the weird ways a <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> URL might reference a post.

```hack
		if ($post_ID = url_to_postid($pagelinkedto)) {
			$way = 'url_to_postid()';
		} elseif (preg_match('#p/[0-9]{1,}#', $urltest['path'], $match)) {
			// the path defines the post_ID (archives/p/XXXX)
			$blah = explode('/', $match[0]);
			$post_ID = (int) $blah[1];
			$way = 'from the path';
		} elseif (preg_match('#p=[0-9]{1,}#', $urltest['query'], $match)) {
			// the querystring defines the post_ID (?p=XXXX)
			$blah = explode('=', $match[0]);
			$post_ID = (int) $blah[1];
			$way = 'from the querystring';
		} elseif (isset($urltest['fragment'])) {
			// an #anchor is there, it's either...
			if (intval($urltest['fragment'])) {
				// ...an integer #XXXX (simpliest case)
				$post_ID = (int) $urltest['fragment'];
				$way = 'from the fragment (numeric)';
			} elseif (preg_match('/post-[0-9]+/',$urltest['fragment'])) {
				// ...a post id in the form 'post-###'
				$post_ID = preg_replace('/[^0-9]+/', '', $urltest['fragment']);
				$way = 'from the fragment (post-###)';
			} elseif (is_string($urltest['fragment'])) {
				// ...or a string #title, a little more complicated
				$title = preg_replace('/[^a-z0-9]/i', '.', $urltest['fragment']);
				$sql = "SELECT ID FROM $wpdb->posts WHERE post_title RLIKE '$title'";
				if (! ($post_ID = $wpdb->get_var($sql)) ) {
					// returning unknown error '0' is better than die()ing
			  		return new IXR_Error(0, '');
				}
				$way = 'from the fragment (title)';
			}
		} else {
			// TODO: Attempt to extract a post ID from the given URL
	  		return new IXR_Error(33, 'The specified target URI cannot be used as a target. It either doesn\'t exist, or it is not a pingback-enabled resource.');
		}
		$post_ID = (int) $post_ID;


		logIO("O","(PB) URI='$pagelinkedto' ID='$post_ID' Found='$way'");

```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/functions.php" line="181">

---

<SwmToken path="wp-includes/functions.php" pos="181:2:2" line-data="function url_to_postid($url) {">`url_to_postid`</SwmToken> tries to extract a post ID from a URL. It first checks for direct query params, then normalizes the URL (removes anchors, queries, adjusts www, strips <SwmPath>[index.php](index.php)</SwmPath>, trims slashes), and finally matches it against rewrite rules. If it finds a match, it runs a query to get the post ID; otherwise, it returns 0.

```hack
function url_to_postid($url) {
	global $wp_rewrite;

	// First, check to see if there is a 'p=N' or 'page_id=N' to match against
	preg_match('#[?&](p|page_id)=(\d+)#', $url, $values);
	$id = intval($values[2]);
	if ( $id ) return $id;

	// Check to see if we are using rewrite rules
	$rewrite = $wp_rewrite->wp_rewrite_rules();

	// Not using rewrite rules, and 'p=N' and 'page_id=N' methods failed, so we're out of options
	if ( empty($rewrite) )
		return 0;

	// $url cleanup by Mark Jaquith
	// This fixes things like #anchors, ?query=strings, missing 'www.',
	// added 'www.', or added 'index.php/' that will mess up our WP_Query
	// and return a false negative

	// Get rid of the #anchor
	$url_split = explode('#', $url);
	$url = $url_split[0];

	// Get rid of URI ?query=string
	$url_split = explode('?', $url);
	$url = $url_split[0];

	// Add 'www.' if it is absent and should be there
	if ( false !== strpos(get_settings('home'), '://www.') && false === strpos($url, '://www.') )
		$url = str_replace('://', '://www.', $url);

	// Strip 'www.' if it is present and shouldn't be
	if ( false === strpos(get_settings('home'), '://www.') )
		$url = str_replace('://www.', '://', $url);

	// Strip 'index.php/' if we're not using path info permalinks
	if ( false === strpos($rewrite, 'index.php/') )
		$url = str_replace('index.php/', '', $url);

	if ( false !== strpos($url, get_settings('home')) ) {
		// Chop off http://domain.com
		$url = str_replace(get_settings('home'), '', $url);
	} else {
		// Chop off /path/to/blog
		$home_path = parse_url(get_settings('home'));
		$home_path = $home_path['path'];
		$url = str_replace($home_path, '', $url);
	}

	// Trim leading and lagging slashes
	$url = trim($url, '/');

	$request = $url;

	// Done with cleanup

	// Look for matches.
	$request_match = $request;
	foreach ($rewrite as $match => $query) {
		// If the requesting file is the anchor of the match, prepend it
		// to the path info.
		if ( (! empty($url)) && (strpos($match, $url) === 0) ) {
			$request_match = $url . '/' . $request;
		}

		if ( preg_match("!^$match!", $request_match, $matches) ) {
			// Got a match.
			// Trim the query of everything up to the '?'.
			$query = preg_replace("!^.+\?!", '', $query);

			// Substitute the substring matches into the query.
			eval("\$query = \"$query\";");
			$query = new WP_Query($query);
			if ( $query->is_single || $query->is_page )
				return $query->post->ID;
			else
				return 0;
		}
	}
	return 0;
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="1151">

---

In <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken>, after getting the post ID, we fetch the post object to make sure it exists before moving on.

```hack
		$post = get_post($post_ID);

		if ( !$post ) // Post_ID not found
	  		return new IXR_Error(33, 'The specified target URI cannot be used as a target. It either doesn\'t exist, or it is not a pingback-enabled resource.');

```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/functions.php" line="602">

---

<SwmToken path="wp-includes/functions.php" pos="602:3:3" line-data="function &amp;get_post(&amp;$post, $output = OBJECT) {">`get_post`</SwmToken> takes whatever you give it (object, ID, or nothing), figures out what post you mean, and pulls it from cache or DB. If it's a static page, it hands off to <SwmToken path="wp-includes/functions.php" pos="612:3:3" line-data="			return get_page($post, $output);">`get_page`</SwmToken>. It also supports returning the post as an object or array, depending on what you want.

```hack
function &get_post(&$post, $output = OBJECT) {
	global $post_cache, $wpdb;

	if ( empty($post) ) {
		if ( isset($GLOBALS['post']) )
			$_post = & $GLOBALS['post'];
		else
			$_post = null;
	} elseif ( is_object($post) ) {
		if ( 'static' == $post->post_status )
			return get_page($post, $output);
		if ( !isset($post_cache[$post->ID]) )
			$post_cache[$post->ID] = &$post;
		$_post = & $post_cache[$post->ID];
	} else {
		$post = (int) $post;
		if ( $_post = wp_cache_get($post, 'pages') )
			return get_page($_post, $output);
		elseif ( isset($post_cache[$post]) )
			$_post = & $post_cache[$post];
		else {
			$query = "SELECT * FROM $wpdb->posts WHERE ID = '$post' LIMIT 1";
			$_post = & $wpdb->get_row($query);
			if ( 'static' == $_post->post_status )
				return get_page($_post, $output);
			$post_cache[$post] = & $_post;
		}
	}

	if ( defined(WP_IMPORTING) )
		unset($post_cache);

	if ( $output == OBJECT ) {
		return $_post;
	} elseif ( $output == ARRAY_A ) {
		return get_object_vars($_post);
	} elseif ( $output == ARRAY_N ) {
		return array_values(get_object_vars($_post));
	} else {
		return $_post;
	}
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="1156">

---

Back in <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken>, after confirming the post exists, we check that the source URL isn't the same as the target, verify pings are open, and make sure we haven't already received this pingback. Then we fetch the source page, look for a link to the target, and grab some context around it for the comment. If all checks pass, we prep the comment data for insertion.

```hack
		if ( $post_ID == url_to_postid($pagelinkedfrom) )
			return new IXR_Error(0, 'The source URI and the target URI cannot both point to the same resource.');

		// Check if pings are on
		if ( 'closed' == $post->ping_status )
	  		return new IXR_Error(33, 'The specified target URI cannot be used as a target. It either doesn\'t exist, or it is not a pingback-enabled resource.');

		// Let's check that the remote site didn't already pingback this entry
		$result = $wpdb->get_results("SELECT * FROM $wpdb->comments WHERE comment_post_ID = '$post_ID' AND comment_author_url = '$pagelinkedfrom'");

		if ( $wpdb->num_rows ) // We already have a Pingback from this URL
	  		return new IXR_Error(48, 'The pingback has already been registered.');

		// very stupid, but gives time to the 'from' server to publish !
		sleep(1);

		// Let's check the remote site
		$linea = wp_remote_fopen( $pagelinkedfrom );
		if ( !$linea )
	  		return new IXR_Error(16, 'The source URI does not exist.');

		// Work around bug in strip_tags():
		$linea = str_replace('<!DOC', '<DOC', $linea);
		$linea = preg_replace( '/[\s\r\n\t]+/', ' ', $linea ); // normalize spaces
		$linea = preg_replace( "/ <(h1|h2|h3|h4|h5|h6|p|th|td|li|dt|dd|pre|caption|input|textarea|button|body)[^>]*>/", "\n\n", $linea );

		preg_match('|<title>([^<]*?)</title>|is', $linea, $matchtitle);
		$title = $matchtitle[1];
		if ( empty( $title ) )
			return new IXR_Error(32, 'We cannot find a title on that page.');

		$linea = strip_tags( $linea, '<a>' ); // just keep the tag we need

		$p = explode( "\n\n", $linea );
		
		$sem_regexp_pb = "/(\\/|\\\|\*|\?|\+|\.|\^|\\$|\(|\)|\[|\]|\||\{|\})/";
		$sem_regexp_fix = "\\\\$1";
		$link = preg_replace( $sem_regexp_pb, $sem_regexp_fix, $pagelinkedfrom );
		
		$finished = false;
		foreach ( $p as $para ) {
			if ( $finished )
				continue;
			if ( strstr( $para, $pagelinkedto ) ) {
				$context = preg_replace( "/.*<a[^>]+".$link."[^>]*>([^>]+)<\/a>.*/", "$1", $para );
				$excerpt = strip_tags( $para );
				$excerpt = trim( $excerpt );
				$use     = preg_quote( $context );
				$excerpt = preg_replace("|.*?\s(.{0,100}$use.{0,100})\s|s", "$1", $excerpt);
				$finished = true;
			}
		}

		if ( empty($context) ) // URL pattern not found
			return new IXR_Error(17, 'The source URI does not contain a link to the target URI, and so cannot be used as a source.');

		$pagelinkedfrom = preg_replace('#&([^amp\;])#is', '&amp;$1', $pagelinkedfrom);

		$context = '[...] ' . wp_specialchars( $excerpt ) . ' [...]';
		$original_pagelinkedfrom = $pagelinkedfrom;
		$pagelinkedfrom = $wpdb->escape( $pagelinkedfrom );
		$original_title = $title;

		$comment_post_ID = (int) $post_ID;
		$comment_author = $title;
		$this->escape($comment_author);
		$comment_author_url = $pagelinkedfrom;
		$comment_content = $context;
		$this->escape($comment_content);
		$comment_type = 'pingback';

		$commentdata = compact('comment_post_ID', 'comment_author', 'comment_author_url', 'comment_content', 'comment_type');

```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="1229">

---

Finally in <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken>, we insert the pingback as a comment using <SwmToken path="xmlrpc.php" pos="1229:1:1" line-data="		wp_new_comment($commentdata);">`wp_new_comment`</SwmToken>, fire the <SwmToken path="xmlrpc.php" pos="1230:4:4" line-data="		do_action(&#39;pingback_post&#39;, $wpdb-&gt;insert_id);">`pingback_post`</SwmToken> action, and return a success message. This hands off to the comment system for storage and notifications.

```hack
		wp_new_comment($commentdata);
		do_action('pingback_post', $wpdb->insert_id);
		
		return "Pingback from $pagelinkedfrom to $pagelinkedto registered. Keep the web talking! :-)";
	}
```

---

</SwmSnippet>

# Processing and Notifying on New Comments

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
  node1["Receive new comment data"] --> node2["Process and filter comment"]
  click node1 openCode "wp-includes/comment-functions.php:38:39"
  click node2 openCode "wp-includes/comment-functions.php:39:51"
  node2 --> node3["Determine comment approval status"]
  click node3 openCode "wp-includes/comment-functions.php:53:53"
  node3 --> node4{"Is comment marked as spam?"}
  click node4 openCode "wp-includes/comment-functions.php:59:60"
  node4 -->|"Yes"| node8["Store comment for later review"]
  click node8 openCode "wp-includes/comment-functions.php:59:62"
  node4 -->|"No"| node5{"Is comment pending moderation?"}
  click node5 openCode "wp-includes/comment-functions.php:60:61"
  node5 -->|"Yes"| node6["Notify moderator"]
  click node6 openCode "wp-includes/pluggable-functions.php:460:493"
  node5 -->|"No (comment is approved)"| node7{"Should notify post author?"}
  click node7 openCode "wp-includes/comment-functions.php:65:66"
  node7 -->|"Yes"| node9["Notify post author"]
  click node9 openCode "wp-includes/pluggable-functions.php:383:451"
  node7 -->|"No (notification not needed)"| node10["Return comment ID"]
  click node10 openCode "wp-includes/comment-functions.php:69:70"
  node6 --> node7
  node8 --> node10
  node9 --> node10
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%   node1["Receive new comment data"] --> node2["Process and filter comment"]
%%   click node1 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:38:39"
%%   click node2 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:39:51"
%%   node2 --> node3["Determine comment approval status"]
%%   click node3 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:53:53"
%%   node3 --> node4{"Is comment marked as spam?"}
%%   click node4 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:59:60"
%%   node4 -->|"Yes"| node8["Store comment for later review"]
%%   click node8 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:59:62"
%%   node4 -->|"No"| node5{"Is comment pending moderation?"}
%%   click node5 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:60:61"
%%   node5 -->|"Yes"| node6["Notify moderator"]
%%   click node6 openCode "<SwmPath>[wp-includes/pluggable-functions.php](wp-includes/pluggable-functions.php)</SwmPath>:460:493"
%%   node5 -->|"No (comment is approved)"| node7{"Should notify post author?"}
%%   click node7 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:65:66"
%%   node7 -->|"Yes"| node9["Notify post author"]
%%   click node9 openCode "<SwmPath>[wp-includes/pluggable-functions.php](wp-includes/pluggable-functions.php)</SwmPath>:383:451"
%%   node7 -->|"No (notification not needed)"| node10["Return comment ID"]
%%   click node10 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:69:70"
%%   node6 --> node7
%%   node8 --> node10
%%   node9 --> node10
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:<SwmToken path="wp-includes/functions.php" pos="2546:6:6" line-data="		padding-bottom: 2px;">`2px`</SwmToken>;
```

<SwmSnippet path="/wp-includes/comment-functions.php" line="38">

---

In <SwmToken path="wp-includes/comment-functions.php" pos="38:2:2" line-data="function wp_new_comment( $commentdata ) {">`wp_new_comment`</SwmToken>, we preprocess and sanitize the comment data, set metadata like IP and date, check if the comment should be approved, insert it into the DB, and trigger hooks. If it's not spam, we notify moderators or authors as needed, which is why we call into <SwmPath>[wp-includes/pluggable-functions.php](wp-includes/pluggable-functions.php)</SwmPath> next for the notification logic.

```hack
function wp_new_comment( $commentdata ) {
	$commentdata = apply_filters('preprocess_comment', $commentdata);

	$commentdata['comment_post_ID'] = (int) $commentdata['comment_post_ID'];
	$commentdata['user_ID']         = (int) $commentdata['user_ID'];

	$commentdata['comment_author_IP'] = $_SERVER['REMOTE_ADDR'];
	$commentdata['comment_agent']     = $_SERVER['HTTP_USER_AGENT'];

	$commentdata['comment_date']     = current_time('mysql');
	$commentdata['comment_date_gmt'] = current_time('mysql', 1);
	

	$commentdata = wp_filter_comment($commentdata);

	$commentdata['comment_approved'] = wp_allow_comment($commentdata);

	$comment_ID = wp_insert_comment($commentdata);

	do_action('comment_post', $comment_ID, $commentdata['comment_approved']);

	if ( 'spam' !== $commentdata['comment_approved'] ) { // If it's spam save it silently for later crunching
		if ( '0' == $commentdata['comment_approved'] )
			wp_notify_moderator($comment_ID);

		$post = &get_post($commentdata['comment_post_ID']); // Don't notify if it's your own comment

		if ( get_settings('comments_notify') && $commentdata['comment_approved'] && $post->post_author != $commentdata['user_ID'] )
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/pluggable-functions.php" line="460">

---

<SwmToken path="wp-includes/pluggable-functions.php" pos="460:2:2" line-data="function wp_notify_moderator($comment_id) {">`wp_notify_moderator`</SwmToken> builds an email with all the details about the pending comment, including links to approve/delete and a count of comments waiting for approval. It applies filters so plugins can tweak the message or subject, then sends the email to the admin.

```hack
function wp_notify_moderator($comment_id) {
	global $wpdb;

	if( get_settings( "moderation_notify" ) == 0 )
		return true; 
    
	$comment = $wpdb->get_row("SELECT * FROM $wpdb->comments WHERE comment_ID='$comment_id' LIMIT 1");
	$post = $wpdb->get_row("SELECT * FROM $wpdb->posts WHERE ID='$comment->comment_post_ID' LIMIT 1");

	$comment_author_domain = @gethostbyaddr($comment->comment_author_IP);
	$comments_waiting = $wpdb->get_var("SELECT count(comment_ID) FROM $wpdb->comments WHERE comment_approved = '0'");

	$notify_message  = sprintf( __('A new comment on the post #%1$s "%2$s" is waiting for your approval'), $post->ID, $post->post_title ) . "\r\n";
	$notify_message .= get_permalink($comment->comment_post_ID) . "\r\n\r\n";
	$notify_message .= sprintf( __('Author : %1$s (IP: %2$s , %3$s)'), $comment->comment_author, $comment->comment_author_IP, $comment_author_domain ) . "\r\n";
	$notify_message .= sprintf( __('E-mail : %s'), $comment->comment_author_email ) . "\r\n";
	$notify_message .= sprintf( __('URI    : %s'), $comment->comment_author_url ) . "\r\n";
	$notify_message .= sprintf( __('Whois  : http://ws.arin.net/cgi-bin/whois.pl?queryinput=%s'), $comment->comment_author_IP ) . "\r\n";
	$notify_message .= __('Comment: ') . "\r\n" . $comment->comment_content . "\r\n\r\n";
	$notify_message .= sprintf( __('To approve this comment, visit: %s'),  get_settings('siteurl').'/wp-admin/post.php?action=mailapprovecomment&p='.$comment->comment_post_ID."&comment=$comment_id" ) . "\r\n";
	$notify_message .= sprintf( __('To delete this comment, visit: %s'), get_settings('siteurl').'/wp-admin/post.php?action=confirmdeletecomment&p='.$comment->comment_post_ID."&comment=$comment_id" ) . "\r\n";
	$notify_message .= sprintf( __('Currently %s comments are waiting for approval. Please visit the moderation panel:'), $comments_waiting ) . "\r\n";
	$notify_message .= get_settings('siteurl') . "/wp-admin/moderation.php\r\n";

	$subject = sprintf( __('[%1$s] Please moderate: "%2$s"'), get_settings('blogname'), $post->post_title );
	$admin_email = get_settings('admin_email');

	$notify_message = apply_filters('comment_moderation_text', $notify_message, $comment_id);
	$subject = apply_filters('comment_moderation_subject', $subject, $comment_id);

	@wp_mail($admin_email, $subject, $notify_message);
    
	return true;
}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/comment-functions.php" line="66">

---

Back in <SwmToken path="xmlrpc.php" pos="1229:1:1" line-data="		wp_new_comment($commentdata);">`wp_new_comment`</SwmToken>, after handling moderator notifications, we check if the post author should be notified (approved comment, not their own). If so, we call <SwmToken path="wp-includes/comment-functions.php" pos="66:1:1" line-data="			wp_notify_postauthor($comment_ID, $commentdata[&#39;comment_type&#39;]);">`wp_notify_postauthor`</SwmToken> from <SwmPath>[wp-includes/pluggable-functions.php](wp-includes/pluggable-functions.php)</SwmPath> to send the email.

```hack
			wp_notify_postauthor($comment_ID, $commentdata['comment_type']);
	}

	return $comment_ID;
}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/pluggable-functions.php" line="383">

---

<SwmToken path="wp-includes/pluggable-functions.php" pos="383:2:2" line-data="function wp_notify_postauthor($comment_id, $comment_type=&#39;&#39;) {">`wp_notify_postauthor`</SwmToken> builds an email for the post author, with different content depending on whether it's a comment, trackback, or pingback. It sets up headers, applies filters for plugins to customize, and sends the email.

```hack
function wp_notify_postauthor($comment_id, $comment_type='') {
	global $wpdb;
    
	$comment = get_comment($comment_id);
	$post    = get_post($comment->comment_post_ID);
	$user    = get_userdata( $post->post_author );

	if ('' == $user->user_email) return false; // If there's no email to send the comment to

	$comment_author_domain = @gethostbyaddr($comment->comment_author_IP);

	$blogname = get_settings('blogname');
	
	if ( empty( $comment_type ) ) $comment_type = 'comment';
	
	if ('comment' == $comment_type) {
		$notify_message  = sprintf( __('New comment on your post #%1$s "%2$s"'), $comment->comment_post_ID, $post->post_title ) . "\r\n";
		$notify_message .= sprintf( __('Author : %1$s (IP: %2$s , %3$s)'), $comment->comment_author, $comment->comment_author_IP, $comment_author_domain ) . "\r\n";
		$notify_message .= sprintf( __('E-mail : %s'), $comment->comment_author_email ) . "\r\n";
		$notify_message .= sprintf( __('URI    : %s'), $comment->comment_author_url ) . "\r\n";
		$notify_message .= sprintf( __('Whois  : http://ws.arin.net/cgi-bin/whois.pl?queryinput=%s'), $comment->comment_author_IP ) . "\r\n";
		$notify_message .= __('Comment: ') . "\r\n" . $comment->comment_content . "\r\n\r\n";
		$notify_message .= __('You can see all comments on this post here: ') . "\r\n";
		$subject = sprintf( __('[%1$s] Comment: "%2$s"'), $blogname, $post->post_title );
	} elseif ('trackback' == $comment_type) {
		$notify_message  = sprintf( __('New trackback on your post #%1$s "%2$s"'), $comment->comment_post_ID, $post->post_title ) . "\r\n";
		$notify_message .= sprintf( __('Website: %1$s (IP: %2$s , %3$s)'), $comment->comment_author, $comment->comment_author_IP, $comment_author_domain ) . "\r\n";
		$notify_message .= sprintf( __('URI    : %s'), $comment->comment_author_url ) . "\r\n";
		$notify_message .= __('Excerpt: ') . "\r\n" . $comment->comment_content . "\r\n\r\n";
		$notify_message .= __('You can see all trackbacks on this post here: ') . "\r\n";
		$subject = sprintf( __('[%1$s] Trackback: "%2$s"'), $blogname, $post->post_title );
	} elseif ('pingback' == $comment_type) {
		$notify_message  = sprintf( __('New pingback on your post #%1$s "%2$s"'), $comment->comment_post_ID, $post->post_title ) . "\r\n";
		$notify_message .= sprintf( __('Website: %1$s (IP: %2$s , %3$s)'), $comment->comment_author, $comment->comment_author_IP, $comment_author_domain ) . "\r\n";
		$notify_message .= sprintf( __('URI    : %s'), $comment->comment_author_url ) . "\r\n";
		$notify_message .= __('Excerpt: ') . "\r\n" . sprintf('[...] %s [...]', $comment->comment_content ) . "\r\n\r\n";
		$notify_message .= __('You can see all pingbacks on this post here: ') . "\r\n";
		$subject = sprintf( __('[%1$s] Pingback: "%2$s"'), $blogname, $post->post_title );
	}
	$notify_message .= get_permalink($comment->comment_post_ID) . "#comments\r\n\r\n";
	$notify_message .= sprintf( __('To delete this comment, visit: %s'), get_settings('siteurl').'/wp-admin/post.php?action=confirmdeletecomment&p='.$comment->comment_post_ID."&comment=$comment_id" ) . "\r\n";

	$wp_email = 'wordpress@' . preg_replace('#^www\.#', '', strtolower($_SERVER['SERVER_NAME']));

	if ( '' == $comment->comment_author ) {
		$from = "From: \"$blogname\" <$wp_email>";
		if ( '' != $comment->comment_author_email )
			$reply_to = "Reply-To: $comment->comment_author_email";
 	} else {
		$from = "From: \"$comment->comment_author\" <$wp_email>";
		if ( '' != $comment->comment_author_email )
			$reply_to = "Reply-To: \"$comment->comment_author_email\" <$comment->comment_author_email>";
 	}

	$message_headers = "MIME-Version: 1.0\n"
		. "$from\n"
		. "Content-Type: text/plain; charset=\"" . get_settings('blog_charset') . "\"\n";

	if ( isset($reply_to) )
		$message_headers .= $reply_to . "\n";

	$notify_message = apply_filters('comment_notification_text', $notify_message, $comment_id);
	$subject = apply_filters('comment_notification_subject', $subject, $comment_id);
	$message_headers = apply_filters('comment_notification_headers', $message_headers, $comment_id);

	@wp_mail($user->user_email, $subject, $notify_message, $message_headers);
   
	return true;
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBV29yZFByZXNzUEhQJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="WordPressPHP"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
