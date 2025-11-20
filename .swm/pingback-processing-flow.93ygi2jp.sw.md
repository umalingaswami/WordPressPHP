---
title: Pingback processing flow
---
This document describes the flow of processing a pingback request, which is a notification from an external site linking to a post on the blog. The flow receives source and target <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken>, validates them, determines the target post, checks for duplicates and eligibility, verifies the source page contains the link, and registers the pingback as a comment on the target post.

```mermaid
flowchart TD
  node1["Resolving target post from URL in pingback processing
Receive pingback request
(Resolving target post from URL in pingback processing)"]:::HeadingStyle --> node2{"Is target URL part of the site?
(Resolving target post from URL in pingback processing)"}:::HeadingStyle
  node2 -->|"No"| node3["Reject pingback
(Resolving target post from URL in pingback processing)"]:::HeadingStyle
  node2 -->|"Yes"| node4{"Can determine post ID from target URL?
(Resolving target post from URL in pingback processing)"}:::HeadingStyle
  node4 -->|"No"| node3
  node4 -->|"Yes"| node5{"Does target post exist and is pingback-enabled?
(Resolving target post from URL in pingback processing)"}:::HeadingStyle
  node5 -->|"No"| node3
  node5 -->|"Yes"| node6{"Is source URL different from target URL?
(Resolving target post from URL in pingback processing)"}:::HeadingStyle
  node6 -->|"No"| node3
  node6 -->|"Yes"| node7{"Has source URL already pinged target post?
(Resolving target post from URL in pingback processing)"}:::HeadingStyle
  node7 -->|"Yes"| node3
  node7 -->|"No"| node8{"Does source URL exist and contain link to target URL?
(Resolving target post from URL in pingback processing)"}:::HeadingStyle
  node8 -->|"No"| node3
  node8 -->|"Yes"| node9["Register pingback as comment
(Resolving target post from URL in pingback processing)"]:::HeadingStyle
  node9 --> node10["Return success message
(Resolving target post from URL in pingback processing)"]:::HeadingStyle
  click node1 goToHeading "Resolving target post from URL in pingback processing"
  click node2 goToHeading "Resolving target post from URL in pingback processing"
  click node3 goToHeading "Resolving target post from URL in pingback processing"
  click node4 goToHeading "Resolving target post from URL in pingback processing"
  click node5 goToHeading "Resolving target post from URL in pingback processing"
  click node6 goToHeading "Resolving target post from URL in pingback processing"
  click node7 goToHeading "Resolving target post from URL in pingback processing"
  click node8 goToHeading "Resolving target post from URL in pingback processing"
  click node9 goToHeading "Resolving target post from URL in pingback processing"
  click node10 goToHeading "Resolving target post from URL in pingback processing"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% flowchart TD
%%   node1["Resolving target post from URL in pingback processing
%% Receive pingback request
%% (Resolving target post from URL in pingback processing)"]:::HeadingStyle --> node2{"Is target URL part of the site?
%% (Resolving target post from URL in pingback processing)"}:::HeadingStyle
%%   node2 -->|"No"| node3["Reject pingback
%% (Resolving target post from URL in pingback processing)"]:::HeadingStyle
%%   node2 -->|"Yes"| node4{"Can determine post ID from target URL?
%% (Resolving target post from URL in pingback processing)"}:::HeadingStyle
%%   node4 -->|"No"| node3
%%   node4 -->|"Yes"| node5{"Does target post exist and is <SwmToken path="xmlrpc.php" pos="1144:54:56" line-data="	  		return new IXR_Error(33, &#39;The specified target URI cannot be used as a target. It either doesn\&#39;t exist, or it is not a pingback-enabled resource.&#39;);">`pingback-enabled`</SwmToken>?
%% (Resolving target post from URL in pingback processing)"}:::HeadingStyle
%%   node5 -->|"No"| node3
%%   node5 -->|"Yes"| node6{"Is source URL different from target URL?
%% (Resolving target post from URL in pingback processing)"}:::HeadingStyle
%%   node6 -->|"No"| node3
%%   node6 -->|"Yes"| node7{"Has source URL already pinged target post?
%% (Resolving target post from URL in pingback processing)"}:::HeadingStyle
%%   node7 -->|"Yes"| node3
%%   node7 -->|"No"| node8{"Does source URL exist and contain link to target URL?
%% (Resolving target post from URL in pingback processing)"}:::HeadingStyle
%%   node8 -->|"No"| node3
%%   node8 -->|"Yes"| node9["Register pingback as comment
%% (Resolving target post from URL in pingback processing)"]:::HeadingStyle
%%   node9 --> node10["Return success message
%% (Resolving target post from URL in pingback processing)"]:::HeadingStyle
%%   click node1 goToHeading "Resolving target post from URL in pingback processing"
%%   click node2 goToHeading "Resolving target post from URL in pingback processing"
%%   click node3 goToHeading "Resolving target post from URL in pingback processing"
%%   click node4 goToHeading "Resolving target post from URL in pingback processing"
%%   click node5 goToHeading "Resolving target post from URL in pingback processing"
%%   click node6 goToHeading "Resolving target post from URL in pingback processing"
%%   click node7 goToHeading "Resolving target post from URL in pingback processing"
%%   click node8 goToHeading "Resolving target post from URL in pingback processing"
%%   click node9 goToHeading "Resolving target post from URL in pingback processing"
%%   click node10 goToHeading "Resolving target post from URL in pingback processing"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:<SwmToken path="wp-includes/functions.php" pos="2546:6:6" line-data="		padding-bottom: 2px;">`2px`</SwmToken>;
```

# Resolving target post from URL in pingback processing

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Receive pingback request with source and target URLs"] --> node2{"Is target URL part of the site?"}
    click node1 openCode "xmlrpc.php:1086:1097"
    node2 -->|"No"| node3["Return error: No link to us"]
    click node2 openCode "xmlrpc.php:1102:1104"
    node2 -->|"Yes"| node4{"Can determine post ID from target URL?"}
    click node4 openCode "xmlrpc.php:1110:1146"
    node4 -->|"No"| node3
    node4 -->|"Yes"| node6{"Does target post exist?"}
    click node6 openCode "xmlrpc.php:1151:1154"
    node6 -->|"No"| node3
    node6 -->|"Yes"| node8{"Are source and target URLs the same?"}
    click node8 openCode "xmlrpc.php:1156:1157"
    node8 -->|"Yes"| node9["Return error: Source and target cannot be the same"]
    click node9 openCode "xmlrpc.php:1157:1158"
    node8 -->|"No"| node10{"Is pinging enabled for target post?"}
    click node10 openCode "xmlrpc.php:1160:1161"
    node10 -->|"No"| node3
    node10 -->|"Yes"| node12{"Has source URL already pinged target post?"}
    click node12 openCode "xmlrpc.php:1164:1167"
    node12 -->|"Yes"| node13["Return error: Pingback already registered"]
    click node13 openCode "xmlrpc.php:1167:1168"
    node12 -->|"No"| node14{"Does source URL exist?"}
    click node14 openCode "xmlrpc.php:1173:1175"
    node14 -->|"No"| node15["Return error: Source URI does not exist"]
    click node15 openCode "xmlrpc.php:1175:1176"
    node14 -->|"Yes"| loop1

    subgraph loop1["Loop through paragraphs in source page"]
        node16{"Does paragraph contain link to target URL?"}
        click node16 openCode "xmlrpc.php:1196:1206"
        node16 -->|"Yes"| node17["Extract link context and excerpt"]
        click node17 openCode "xmlrpc.php:1200:1205"
        node16 -->|"No"| node18["Check next paragraph or end loop"]
        click node18 openCode "xmlrpc.php:1196:1206"
    end

    node18 --> node19{"Is link context found?"}
    click node19 openCode "xmlrpc.php:1209:1210"
    node19 -->|"No"| node20["Return error: Source URI does not contain link to target URI"]
    click node20 openCode "xmlrpc.php:1210:1211"
    node19 -->|"Yes"| node21["Register pingback as comment on target post"]
    click node21 openCode "xmlrpc.php:1229:1231"
    node21 --> node22["Return success message"]
    click node22 openCode "xmlrpc.php:1232:1233"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Receive pingback request with source and target <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken>"] --> node2{"Is target URL part of the site?"}
%%     click node1 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1086:1097"
%%     node2 -->|"No"| node3["Return error: No link to us"]
%%     click node2 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1102:1104"
%%     node2 -->|"Yes"| node4{"Can determine post ID from target URL?"}
%%     click node4 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1110:1146"
%%     node4 -->|"No"| node3
%%     node4 -->|"Yes"| node6{"Does target post exist?"}
%%     click node6 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1151:1154"
%%     node6 -->|"No"| node3
%%     node6 -->|"Yes"| node8{"Are source and target <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken> the same?"}
%%     click node8 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1156:1157"
%%     node8 -->|"Yes"| node9["Return error: Source and target cannot be the same"]
%%     click node9 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1157:1158"
%%     node8 -->|"No"| node10{"Is pinging enabled for target post?"}
%%     click node10 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1160:1161"
%%     node10 -->|"No"| node3
%%     node10 -->|"Yes"| node12{"Has source URL already pinged target post?"}
%%     click node12 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1164:1167"
%%     node12 -->|"Yes"| node13["Return error: Pingback already registered"]
%%     click node13 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1167:1168"
%%     node12 -->|"No"| node14{"Does source URL exist?"}
%%     click node14 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1173:1175"
%%     node14 -->|"No"| node15["Return error: Source URI does not exist"]
%%     click node15 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1175:1176"
%%     node14 -->|"Yes"| loop1
%% 
%%     subgraph loop1["Loop through paragraphs in source page"]
%%         node16{"Does paragraph contain link to target URL?"}
%%         click node16 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1196:1206"
%%         node16 -->|"Yes"| node17["Extract link context and excerpt"]
%%         click node17 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1200:1205"
%%         node16 -->|"No"| node18["Check next paragraph or end loop"]
%%         click node18 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1196:1206"
%%     end
%% 
%%     node18 --> node19{"Is link context found?"}
%%     click node19 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1209:1210"
%%     node19 -->|"No"| node20["Return error: Source URI does not contain link to target URI"]
%%     click node20 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1210:1211"
%%     node19 -->|"Yes"| node21["Register pingback as comment on target post"]
%%     click node21 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1229:1231"
%%     node21 --> node22["Return success message"]
%%     click node22 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:1232:1233"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:<SwmToken path="wp-includes/functions.php" pos="2546:6:6" line-data="		padding-bottom: 2px;">`2px`</SwmToken>;
```

This section handles the process of resolving the target post from a URL during pingback processing in <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken>. It validates the <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken>, determines the post ID from the target URL, verifies the post's existence and pingback eligibility, checks for duplicate pingbacks, fetches and parses the source page content to confirm the link, and finally registers the pingback as a comment on the target post.

| Category        | Rule Name                    | Description                                                                                                                                                                                                           |
| --------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data validation | Target URL must be local     | The target URL must belong to the <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> site to be considered valid for pingback processing. |
| Data validation | Post ID extraction from URL  | The system must be able to determine a valid post ID from the target URL using multiple URL parsing methods.                                                                                                          |
| Data validation | Target post existence        | The target post identified by the post ID must exist in the system for the pingback to proceed.                                                                                                                       |
| Data validation | No self-pingbacks            | The source URL and target URL cannot be the same to avoid self-pingbacks.                                                                                                                                             |
| Data validation | Pingbacks enabled check      | Pingbacks must be enabled for the target post; if pinging is closed, the pingback is rejected.                                                                                                                        |
| Data validation | No duplicate pingbacks       | Duplicate pingbacks from the same source URL to the same target post are not allowed.                                                                                                                                 |
| Data validation | Source URL existence         | The source URL must exist and be reachable to validate the pingback source.                                                                                                                                           |
| Data validation | Source contains target link  | The source page content must contain a link to the target URL to validate the pingback.                                                                                                                               |
| Business logic  | Register pingback as comment | When a valid pingback is confirmed, it must be registered as a comment on the target post with appropriate metadata including author, URL, and excerpt.                                                               |

<SwmSnippet path="/xmlrpc.php" line="1086">

---

In <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken> we start by cleaning up the source and target <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken> and verifying the target URL belongs to our site. Then we prepare to find which post the pingback targets by parsing the URL in multiple ways. We call <SwmToken path="xmlrpc.php" pos="1102:46:46" line-data="		$pos1 = strpos($pagelinkedto, str_replace(array(&#39;http://www.&#39;,&#39;http://&#39;,&#39;https://www.&#39;,&#39;https://&#39;), &#39;&#39;, get_settings(&#39;home&#39;)));">`get_settings`</SwmToken> next to get the site's home URL for comparison and normalization, which helps us confirm the target URL is local and extract the post ID reliably.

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

<SwmToken path="wp-includes/functions.php" pos="303:2:2" line-data="function get_settings($setting) {">`get_settings`</SwmToken> first tries to get the requested setting from cache to avoid database hits. If not cached, it queries the database and caches the result. It returns 'siteurl' if 'home' is empty, trims trailing slashes from key URL settings, and applies filters before returning the value.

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

After getting the home URL, <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken> tries multiple ways to extract the post ID from the target URL: using <SwmToken path="xmlrpc.php" pos="1111:7:9" line-data="			$way = &#39;url_to_postid()&#39;;">`url_to_postid()`</SwmToken>, checking the path for 'p/number', the query string for 'p=number', and the fragment for numeric IDs or titles. If none match, it returns an error.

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

<SwmToken path="wp-includes/functions.php" pos="181:2:2" line-data="function url_to_postid($url) {">`url_to_postid`</SwmToken> cleans the URL by removing anchors, query strings, and normalizing 'www.' to match the site's home URL. Then it iterates over rewrite rules to find a match, runs a query, and returns the post ID if it finds a single post or page.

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

<SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken> verifies the post exists by calling <SwmToken path="xmlrpc.php" pos="1151:6:6" line-data="		$post = get_post($post_ID);">`get_post`</SwmToken>, returning an error if not found.

```hack
		$post = get_post($post_ID);

		if ( !$post ) // Post_ID not found
	  		return new IXR_Error(33, 'The specified target URI cannot be used as a target. It either doesn\'t exist, or it is not a pingback-enabled resource.');

```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/functions.php" line="602">

---

<SwmToken path="wp-includes/functions.php" pos="602:3:3" line-data="function &amp;get_post(&amp;$post, $output = OBJECT) {">`get_post`</SwmToken> handles various input types to return a post object, uses caching to reduce DB queries, and delegates 'static' posts to <SwmToken path="wp-includes/functions.php" pos="612:3:3" line-data="			return get_page($post, $output);">`get_page`</SwmToken>. It supports different output formats.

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

<SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken> fetches the source page content, normalizes it, and looks for the target URL inside paragraphs. It extracts a snippet around the link for the comment content. If no link is found, it errors out.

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

After preparing the comment data, <SwmToken path="xmlrpc.php" pos="1086:3:3" line-data="	function pingback_ping($args) {">`pingback_ping`</SwmToken> calls <SwmToken path="xmlrpc.php" pos="1229:1:1" line-data="		wp_new_comment($commentdata);">`wp_new_comment`</SwmToken> to insert the pingback comment, then triggers the <SwmToken path="xmlrpc.php" pos="1230:4:4" line-data="		do_action(&#39;pingback_post&#39;, $wpdb-&gt;insert_id);">`pingback_post`</SwmToken> action to notify the system.

```hack
		wp_new_comment($commentdata);
		do_action('pingback_post', $wpdb->insert_id);
		
		return "Pingback from $pagelinkedfrom to $pagelinkedto registered. Keep the web talking! :-)";
	}
```

---

</SwmSnippet>

# Inserting comments and notifying moderators and authors

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start: Receive new comment data"] --> node2["Preprocess comment data with filters"]
    click node1 openCode "wp-includes/comment-functions.php:38:40"
    node2 --> node3["Sanitize and filter comment data"]
    click node2 openCode "wp-includes/comment-functions.php:39:51"
    node3 --> node4["Determine comment approval status"]
    click node3 openCode "wp-includes/comment-functions.php:51:54"
    node4 --> node5["Insert comment into database"]
    click node4 openCode "wp-includes/comment-functions.php:53:56"
    node5 --> node6{"Is comment spam?"}
    click node5 openCode "wp-includes/comment-functions.php:55:56"
    node6 -->|"Yes"| node7["Skip notifications"]
    node6 -->|"No"| node8{"Is comment pending moderation?"}
    node8 -->|"Yes"| node9["Notify moderator"]
    click node9 openCode "wp-includes/comment-functions.php:60:62"
    node8 -->|"No"| node10{"Notify post author?"}
    node10 -->|"Yes"| node11["Notify post author"]
    click node11 openCode "wp-includes/comment-functions.php:63:67"
    node10 -->|"No"| node12["End"]
    node7 --> node12
    node9 --> node12
    node11 --> node12
    node12["Return comment ID"]
    click node12 openCode "wp-includes/comment-functions.php:69:70"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start: Receive new comment data"] --> node2["Preprocess comment data with filters"]
%%     click node1 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:38:40"
%%     node2 --> node3["Sanitize and filter comment data"]
%%     click node2 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:39:51"
%%     node3 --> node4["Determine comment approval status"]
%%     click node3 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:51:54"
%%     node4 --> node5["Insert comment into database"]
%%     click node4 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:53:56"
%%     node5 --> node6{"Is comment spam?"}
%%     click node5 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:55:56"
%%     node6 -->|"Yes"| node7["Skip notifications"]
%%     node6 -->|"No"| node8{"Is comment pending moderation?"}
%%     node8 -->|"Yes"| node9["Notify moderator"]
%%     click node9 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:60:62"
%%     node8 -->|"No"| node10{"Notify post author?"}
%%     node10 -->|"Yes"| node11["Notify post author"]
%%     click node11 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:63:67"
%%     node10 -->|"No"| node12["End"]
%%     node7 --> node12
%%     node9 --> node12
%%     node11 --> node12
%%     node12["Return comment ID"]
%%     click node12 openCode "<SwmPath>[wp-includes/comment-functions.php](wp-includes/comment-functions.php)</SwmPath>:69:70"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:<SwmToken path="wp-includes/functions.php" pos="2546:6:6" line-data="		padding-bottom: 2px;">`2px`</SwmToken>;
```

This section handles the insertion of new comments into the <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> database and the notification process for moderators and post authors based on comment status and settings.

| Category       | Rule Name                     | Description                                                                                                                                                                                 |
| -------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Approval status determination | Each comment must have an approval status assigned based on predefined criteria to determine if it is approved, pending moderation, or marked as spam.                                      |
| Business logic | Spam comment handling         | Comments identified as spam must be saved silently without triggering any notifications to moderators or authors.                                                                           |
| Business logic | Moderator notification        | If a comment is pending moderation and moderation notifications are enabled, moderators must be notified with detailed information and links to approve or delete the comment.              |
| Business logic | Post author notification      | If the comment is approved, post author notifications are enabled, and the author is not the commenter, the post author must be notified with comment details tailored to the comment type. |

<SwmSnippet path="/wp-includes/comment-functions.php" line="38">

---

In <SwmToken path="wp-includes/comment-functions.php" pos="38:2:2" line-data="function wp_new_comment( $commentdata ) {">`wp_new_comment`</SwmToken> the comment data is filtered and sanitized, approval status is determined, and the comment is inserted into the DB. Then it triggers hooks and conditionally notifies moderators and authors.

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

<SwmToken path="wp-includes/pluggable-functions.php" pos="460:2:2" line-data="function wp_notify_moderator($comment_id) {">`wp_notify_moderator`</SwmToken> checks if moderation notifications are enabled, then builds and sends an email to the admin with comment details and moderation links, allowing plugins to customize the message.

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

After sending moderator notifications, <SwmToken path="xmlrpc.php" pos="1229:1:1" line-data="		wp_new_comment($commentdata);">`wp_new_comment`</SwmToken> checks if the post author should be notified and sends the email unless the author is the commenter.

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

<SwmToken path="wp-includes/pluggable-functions.php" pos="383:2:2" line-data="function wp_notify_postauthor($comment_id, $comment_type=&#39;&#39;) {">`wp_notify_postauthor`</SwmToken> builds and sends an email to the post author with details tailored to the comment type, sets headers, and allows plugins to customize the message.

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
