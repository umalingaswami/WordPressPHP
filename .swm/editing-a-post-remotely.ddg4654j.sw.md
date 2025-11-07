---
title: Editing a post remotely
---
This document describes how users can update existing posts remotely using XML-RPC. Users submit an edit post request with credentials and updated post data; the system verifies permissions, prepares the new post information, and updates the post in the database. This enables integration with external publishing tools and platforms.

# Editing a Post via XML-RPC

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start edit post request"] --> node2{"Is user authenticated?"}
    click node1 openCode "xmlrpc.php:579:583"
    node2 -->|"No"| node3["Return authentication error"]
    click node2 openCode "xmlrpc.php:591:593"
    click node3 openCode "xmlrpc.php:592:593"
    node2 -->|"Yes"| node4{"Can user edit this post?"}
    click node4 openCode "xmlrpc.php:596:597"
    node4 -->|"No"| node5["Return permission error"]
    click node5 openCode "xmlrpc.php:597:597"
    node4 -->|"Yes"| node6{"Is post status 'publish'?"}
    click node6 openCode "xmlrpc.php:617:617"
    node6 -->|"Yes"| node7{"Can user publish posts?"}
    click node7 openCode "xmlrpc.php:620:621"
    node7 -->|"No"| node8["Return publish permission error"]
    click node8 openCode "xmlrpc.php:621:621"
    node7 -->|"Yes"| node9["Proceed to update post"]
    node6 -->|"No"| node9
    node9 --> node10{"Are categories provided?"}
    click node10 openCode "xmlrpc.php:609:613"
    subgraph loop1["For each category name provided"]
        node10 -->|"Yes"| node11["Convert category name to ID"]
        click node11 openCode "xmlrpc.php:611:612"
        node11 --> node12["Add ID to post categories"]
        click node12 openCode "xmlrpc.php:611:612"
        node12 --> node10
    end
    node10 -->|"No"| node13["Use default categories"]
    click node13 openCode "xmlrpc.php:607:608"
    node11 --> node14["Update post content, metadata, comment/ping status, and date"]
    node13 --> node14
    click node14 openCode "xmlrpc.php:603:650"
    node14 --> node15["Save changes to post"]
    click node15 openCode "xmlrpc.php:653:654"
    node15 --> node16{"Was update successful?"}
    click node16 openCode "xmlrpc.php:654:656"
    node16 -->|"No"| node17["Return update error"]
    click node17 openCode "xmlrpc.php:655:656"
    node16 -->|"Yes"| node18["Return success"]
    click node18 openCode "xmlrpc.php:660:661"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start edit post request"] --> node2{"Is user authenticated?"}
%%     click node1 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:579:583"
%%     node2 -->|"No"| node3["Return authentication error"]
%%     click node2 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:591:593"
%%     click node3 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:592:593"
%%     node2 -->|"Yes"| node4{"Can user edit this post?"}
%%     click node4 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:596:597"
%%     node4 -->|"No"| node5["Return permission error"]
%%     click node5 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:597:597"
%%     node4 -->|"Yes"| node6{"Is post status 'publish'?"}
%%     click node6 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:617:617"
%%     node6 -->|"Yes"| node7{"Can user publish posts?"}
%%     click node7 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:620:621"
%%     node7 -->|"No"| node8["Return publish permission error"]
%%     click node8 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:621:621"
%%     node7 -->|"Yes"| node9["Proceed to update post"]
%%     node6 -->|"No"| node9
%%     node9 --> node10{"Are categories provided?"}
%%     click node10 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:609:613"
%%     subgraph loop1["For each category name provided"]
%%         node10 -->|"Yes"| node11["Convert category name to ID"]
%%         click node11 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:611:612"
%%         node11 --> node12["Add ID to post categories"]
%%         click node12 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:611:612"
%%         node12 --> node10
%%     end
%%     node10 -->|"No"| node13["Use default categories"]
%%     click node13 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:607:608"
%%     node11 --> node14["Update post content, metadata, comment/ping status, and date"]
%%     node13 --> node14
%%     click node14 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:603:650"
%%     node14 --> node15["Save changes to post"]
%%     click node15 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:653:654"
%%     node15 --> node16{"Was update successful?"}
%%     click node16 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:654:656"
%%     node16 -->|"No"| node17["Return update error"]
%%     click node17 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:655:656"
%%     node16 -->|"Yes"| node18["Return success"]
%%     click node18 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:660:661"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/xmlrpc.php" line="579">

---

In <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, we start by authenticating the user with their login and password. If authentication fails, we bail early. Next, we set the current user context so that all permission checks and actions use the right user. We need to call <SwmPath>[wp-includes/pluggable-functions.php](wp-includes/pluggable-functions.php)</SwmPath> next to actually set the current user, which is required for capability checks down the line.

```hack
	function mw_editPost($args) {

	  global $wpdb, $post_default_category;

		$this->escape($args);

	  $post_ID     = (int) $args[0];
	  $user_login  = $args[1];
	  $user_pass   = $args[2];
	  $content_struct = $args[3];
	  $publish     = $args[4];

	  if (!$this->login_pass_ok($user_login, $user_pass)) {
	    return $this->error;
	  }

	  set_current_user(0, $user_login);
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/pluggable-functions.php" line="7">

---

<SwmToken path="wp-includes/pluggable-functions.php" pos="7:2:2" line-data="function set_current_user($id, $name = &#39;&#39;) {">`set_current_user`</SwmToken> just calls <SwmToken path="wp-includes/pluggable-functions.php" pos="8:3:3" line-data="	return wp_set_current_user($id, $name);">`wp_set_current_user`</SwmToken> with the same parameters and returns the result. No extra logic, just a wrapper for compatibility and convenience.

```hack
function set_current_user($id, $name = '') {
	return wp_set_current_user($id, $name);
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="596">

---

Back in <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, after setting the current user, we immediately check if they have permission to edit the post. If not, we return an error. We need to call <SwmPath>[wp-includes/capabilities.php](wp-includes/capabilities.php)</SwmPath> next to actually check the user's capabilities for this post.

```hack
	  if ( !current_user_can('edit_post', $post_ID) )
	    return new IXR_Error(401, 'Sorry, you can not edit this post.');

```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/capabilities.php" line="311">

---

<SwmToken path="wp-includes/capabilities.php" pos="311:2:2" line-data="function current_user_can($capability) {">`current_user_can`</SwmToken> grabs the current user, collects all arguments (capability and extras like post ID), and calls the user's <SwmToken path="wp-includes/capabilities.php" pos="320:12:12" line-data="	return call_user_func_array(array(&amp;$current_user, &#39;has_cap&#39;), $args);">`has_cap`</SwmToken> method. If there's no user, it returns false. This lets us check permissions for specific actions and objects.

```hack
function current_user_can($capability) {
	$current_user = wp_get_current_user();

	$args = array_slice(func_get_args(), 1);
	$args = array_merge(array($capability), $args);

	if ( empty($current_user) )
		return false;

	return call_user_func_array(array(&$current_user, 'has_cap'), $args);
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="599">

---

Back in <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, after checking permissions, we fetch the existing post data and prep it for update. We pull the post, escape it, and extract fields. Then we build the new post data from the incoming structure, converting category names to IDs and handling things like excerpt, more text, status, and comment/ping settings. We need <SwmPath>[wp-includes/functions-post.php](wp-includes/functions-post.php)</SwmPath> next to actually get the post and its categories.

```hack
	  $postdata = wp_get_single_post($post_ID, ARRAY_A);
		$this->escape($postdata);
		extract($postdata, EXTR_SKIP);

	  $post_title = $content_struct['title'];
	  $post_content = apply_filters( 'content_save_pre', $content_struct['description'] );
	  $catnames = $content_struct['categories'];

	  $post_category = array();
		
	  if (is_array($catnames)) {
	    foreach ($catnames as $cat) {
	      $post_category[] = get_cat_ID($cat);
	    }
	  }

	  $post_excerpt = $content_struct['mt_excerpt'];
	  $post_more = $content_struct['mt_text_more'];
	  $post_status = $publish ? 'publish' : 'draft';


```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/functions-post.php" line="389">

---

<SwmToken path="wp-includes/functions-post.php" pos="389:2:2" line-data="function wp_get_single_post($postid = 0, $mode = OBJECT) {">`wp_get_single_post`</SwmToken> gets the post and its categories, returning them in the requested format.

```hack
function wp_get_single_post($postid = 0, $mode = OBJECT) {
	global $wpdb;

	$post = get_post($postid, $mode);
	
	// Set categories
	if($mode == OBJECT) {
		$post->post_category = wp_get_post_cats('',$postid);
	} 
	else {
		$post['post_category'] = wp_get_post_cats('',$postid);
	}

	return $post;
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="620">

---

Back in <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, after prepping the post data, we check if the user can publish if the status is 'publish'. If not, we error out. We also combine main content with 'more' text, handle ping <SwmToken path="xmlrpc.php" pos="1236:17:17" line-data="	/* pingback.extensions.getPingbacks returns an array of URLs">`URLs`</SwmToken>, comment/ping status, and process the post date. All this sets up the final post data array for updating. Capabilities.php is needed again to check publishing rights.

```hack
	  if ( ('publish' == $post_status) && !current_user_can('publish_posts') )
	  	return new IXR_Error(401, 'Sorry, you do not have the right to publish this post.');

	  if ($post_more) {
	    $post_content = $post_content . "\n<!--more-->\n" . $post_more;
	  }

	  $to_ping = $content_struct['mt_tb_ping_urls'];
	  if ( is_array($to_ping) )
	  	$to_ping = implode(' ', $to_ping);
	  
	  $comment_status = (empty($content_struct['mt_allow_comments'])) ?
	    get_settings('default_comment_status')
	    : $content_struct['mt_allow_comments'];

	  $ping_status = (empty($content_struct['mt_allow_pings'])) ?
	    get_settings('default_ping_status')
	    : $content_struct['mt_allow_pings'];

	  // Do some timestamp voodoo
	  $dateCreatedd = $content_struct['dateCreated'];
	  if (!empty($dateCreatedd)) {
	    $dateCreated = $dateCreatedd->getIso();
	    $post_date     = get_date_from_gmt(iso8601_to_datetime($dateCreated));
	    $post_date_gmt = iso8601_to_datetime($dateCreated, GMT);
	  } else {
	    $post_date     = $postdata['post_date'];
	    $post_date_gmt = $postdata['post_date_gmt'];
	  }

	  // We've got all the data -- post it:
	  $newpost = compact('ID', 'post_content', 'post_title', 'post_category', 'post_status', 'post_excerpt', 'comment_status', 'ping_status', 'post_date', 'post_date_gmt', 'to_ping');

```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="653">

---

Back in <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, after all the prep and checks, we call <SwmToken path="xmlrpc.php" pos="653:6:6" line-data="	  $result = wp_update_post($newpost);">`wp_update_post`</SwmToken> to update the post in the database. If it fails, we return an error. If it succeeds, we log the edit and return true. Functions-post.php is needed to actually perform the update.

```hack
	  $result = wp_update_post($newpost);
	  if (!$result) {
	    return new IXR_Error(500, 'Sorry, your entry could not be edited. Something wrong happened.');
	  }

	  logIO('O',"(MW) Edited ! ID: $post_ID");

	  return true;
	}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/functions-post.php" line="420">

---

<SwmToken path="wp-includes/functions-post.php" pos="420:2:2" line-data="function wp_update_post($postarr = array()) {">`wp_update_post`</SwmToken> merges the original post data with new input, overwriting fields as needed. It updates categories only if a new list is provided, clears post dates for drafts without explicit dates, and handles attachments separately by calling a different function. Finally, it updates the post in the database and returns the result.

```hack
function wp_update_post($postarr = array()) {
	global $wpdb;

	if ( is_object($postarr) )
		$postarr = get_object_vars($postarr);

	// First, get all of the original fields
	$post = wp_get_single_post($postarr['ID'], ARRAY_A);	

	// Escape data pulled from DB.
	$post = add_magic_quotes($post);

	// Passed post category list overwrites existing category list if not empty.
 	if ( isset($postarr['post_category']) && is_array($postarr['post_category'])
			 && 0 != count($postarr['post_category']) )
 		$post_cats = $postarr['post_category'];
 	else 
 		$post_cats = $post['post_category'];

	// Drafts shouldn't be assigned a date unless explicitly done so by the user
	if ( 'draft' == $post['post_status'] && empty($postarr['edit_date']) && empty($postarr['post_date']) && 
	     ('0000-00-00 00:00:00' == $post['post_date']) )
		$clear_date = true;
	else
		$clear_date = false;

 	// Merge old and new fields with new fields overwriting old ones.
 	$postarr = array_merge($post, $postarr);
 	$postarr['post_category'] = $post_cats;	
	if ( $clear_date ) {
		$postarr['post_date'] = '';
		$postarr['post_date_gmt'] = '';
	}

	if ($postarr['post_status'] == 'attachment')
		return wp_insert_attachment($postarr);

	return wp_insert_post($postarr);
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBV29yZFByZXNzUEhQJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="WordPressPHP"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
