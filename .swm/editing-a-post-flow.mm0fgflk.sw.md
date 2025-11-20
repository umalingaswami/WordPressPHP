---
title: Editing a post flow
---
This document describes the flow of editing a post via XML-RPC, focusing on user authentication and permission verification. It explains how post data is retrieved, updated, and saved, ensuring that only authorized users can edit or publish posts.

```mermaid
flowchart TD
  node1["Editing a Post via XML-RPC with User Permission Checks
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle --> node2{"Is user authenticated?
(Editing a Post via XML-RPC with User Permission Checks)"}:::HeadingStyle
  node2 -->|"No"| node3["Return authentication error
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle
  node2 -->|"Yes"| node4{"Does user have edit permission?
(Editing a Post via XML-RPC with User Permission Checks)"}:::HeadingStyle
  node4 -->|"No"| node5["Return authorization error
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle
  node4 -->|"Yes"| node6["Prepare and update post data
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle
  node6 --> node7{"Is publishing requested?
(Editing a Post via XML-RPC with User Permission Checks)"}:::HeadingStyle
  node7 -->|"Yes"| node8{"Does user have publish permission?
(Editing a Post via XML-RPC with User Permission Checks)"}:::HeadingStyle
  node8 -->|"No"| node9["Return publish permission error
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle
  node8 -->|"Yes"| node10["Set post status to publish
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle
  node7 -->|"No"| node10
  node10 --> node11["Return success
(Editing a Post via XML-RPC with User Permission Checks)"]:::HeadingStyle
  click node1 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node2 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node3 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node4 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node5 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node6 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node7 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node8 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node9 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node10 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
  click node11 goToHeading "Editing a Post via XML-RPC with User Permission Checks"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Editing a Post via XML-RPC with User Permission Checks

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start editing post"] --> node2{"Is user authenticated?"}
    click node1 openCode "xmlrpc.php:579:585"
    node2 -->|"No"| node3["Return authentication error"]
    click node2 openCode "xmlrpc.php:591:593"
    node2 -->|"Yes"| node4{"Does user have edit permission?"}
    click node4 openCode "xmlrpc.php:596:598"
    node4 -->|"No"| node5["Return authorization error"]
    click node5 openCode "xmlrpc.php:596:598"
    node4 -->|"Yes"| node6["Retrieve current post data"]
    click node6 openCode "xmlrpc.php:599:601"
    node6 --> node7{"Are categories provided?"}
    click node7 openCode "xmlrpc.php:605:613"

    subgraph loop1["For each category name"]
        node7 --> node8["Convert category name to ID"]
        click node8 openCode "xmlrpc.php:610:612"
        node8 --> node7
    end

    node7 --> node9["Prepare post data with updated content and metadata"]
    click node9 openCode "xmlrpc.php:603:651"
    node9 --> node10{"Is publishing requested?"}
    click node10 openCode "xmlrpc.php:619:621"
    node10 -->|"Yes"| node11{"Does user have publish permission?"}
    click node11 openCode "xmlrpc.php:620:621"
    node11 -->|"No"| node12["Return publish permission error"]
    click node12 openCode "xmlrpc.php:620:621"
    node11 -->|"Yes"| node13["Set post status to publish"]
    node10 -->|"No"| node13["Set post status to draft"]
    node13 --> node14["Update post with new data"]
    click node14 openCode "xmlrpc.php:651:654"
    node14 --> node15["Return success"]
    click node15 openCode "xmlrpc.php:660:661"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start editing post"] --> node2{"Is user authenticated?"}
%%     click node1 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:579:585"
%%     node2 -->|"No"| node3["Return authentication error"]
%%     click node2 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:591:593"
%%     node2 -->|"Yes"| node4{"Does user have edit permission?"}
%%     click node4 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:596:598"
%%     node4 -->|"No"| node5["Return authorization error"]
%%     click node5 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:596:598"
%%     node4 -->|"Yes"| node6["Retrieve current post data"]
%%     click node6 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:599:601"
%%     node6 --> node7{"Are categories provided?"}
%%     click node7 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:605:613"
%% 
%%     subgraph loop1["For each category name"]
%%         node7 --> node8["Convert category name to ID"]
%%         click node8 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:610:612"
%%         node8 --> node7
%%     end
%% 
%%     node7 --> node9["Prepare post data with updated content and metadata"]
%%     click node9 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:603:651"
%%     node9 --> node10{"Is publishing requested?"}
%%     click node10 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:619:621"
%%     node10 -->|"Yes"| node11{"Does user have publish permission?"}
%%     click node11 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:620:621"
%%     node11 -->|"No"| node12["Return publish permission error"]
%%     click node12 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:620:621"
%%     node11 -->|"Yes"| node13["Set post status to publish"]
%%     node10 -->|"No"| node13["Set post status to draft"]
%%     node13 --> node14["Update post with new data"]
%%     click node14 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:651:654"
%%     node14 --> node15["Return success"]
%%     click node15 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:660:661"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of editing a post via XML-RPC with user permission checks in <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> 2.0. It covers authentication, authorization, data preparation, and updating the post while enforcing user permissions for editing and publishing.

<SwmSnippet path="/xmlrpc.php" line="579">

---

In <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, we start by escaping input and verifying user credentials. If the login fails, we return an error immediately. Once verified, we set the current user to enable permission checks later. We call <SwmToken path="xmlrpc.php" pos="595:1:1" line-data="	  set_current_user(0, $user_login);">`set_current_user`</SwmToken> from <SwmPath>[wp-includes/pluggable-functions.php](wp-includes/pluggable-functions.php)</SwmPath> to do this, which is why we need that file next.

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

<SwmToken path="wp-includes/pluggable-functions.php" pos="7:2:2" line-data="function set_current_user($id, $name = &#39;&#39;) {">`set_current_user`</SwmToken> is just a wrapper that calls <SwmToken path="wp-includes/pluggable-functions.php" pos="8:3:3" line-data="	return wp_set_current_user($id, $name);">`wp_set_current_user`</SwmToken> with the same parameters and returns its result. It doesn't add any logic, just passes through.

```hack
function set_current_user($id, $name = '') {
	return wp_set_current_user($id, $name);
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="596">

---

After returning from <SwmToken path="xmlrpc.php" pos="595:1:1" line-data="	  set_current_user(0, $user_login);">`set_current_user`</SwmToken>, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> immediately checks if the current user can edit the post using <SwmToken path="xmlrpc.php" pos="596:6:6" line-data="	  if ( !current_user_can(&#39;edit_post&#39;, $post_ID) )">`current_user_can`</SwmToken>. If not, it returns an error denying access. We need to call <SwmToken path="xmlrpc.php" pos="596:6:6" line-data="	  if ( !current_user_can(&#39;edit_post&#39;, $post_ID) )">`current_user_can`</SwmToken> from <SwmPath>[wp-includes/capabilities.php](wp-includes/capabilities.php)</SwmPath> next to perform this check.

```hack
	  if ( !current_user_can('edit_post', $post_ID) )
	    return new IXR_Error(401, 'Sorry, you can not edit this post.');

```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/capabilities.php" line="311">

---

<SwmToken path="wp-includes/capabilities.php" pos="311:2:2" line-data="function current_user_can($capability) {">`current_user_can`</SwmToken> gets the current user object, merges all passed arguments into one array, then calls the user's <SwmToken path="wp-includes/capabilities.php" pos="320:12:12" line-data="	return call_user_func_array(array(&amp;$current_user, &#39;has_cap&#39;), $args);">`has_cap`</SwmToken> method with those arguments to check permissions. If no user is set, it returns false.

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

After permission checks, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> fetches the existing post data and escapes it. It then updates the post title, content, and categories by converting category names to IDs. It also sets the post status to publish or draft based on input and checks if the user can publish if needed.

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

<SwmToken path="wp-includes/functions-post.php" pos="389:2:2" line-data="function wp_get_single_post($postid = 0, $mode = OBJECT) {">`wp_get_single_post`</SwmToken> fetches a post by ID and adds its categories by calling <SwmToken path="wp-includes/functions-post.php" pos="396:8:8" line-data="		$post-&gt;post_category = wp_get_post_cats(&#39;&#39;,$postid);">`wp_get_post_cats`</SwmToken>. It attaches categories differently based on whether the post is an object or array, then returns the post with categories.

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

After loading post data, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> checks if the user can publish when status is 'publish'. It appends 'more' text to content if provided, sets comment and ping status with fallbacks, converts <SwmToken path="xmlrpc.php" pos="640:10:10" line-data="	  $dateCreatedd = $content_struct[&#39;dateCreated&#39;];">`dateCreated`</SwmToken> to <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> date formats, and prepares all data for update.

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

After permission checks, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> calls <SwmToken path="xmlrpc.php" pos="653:6:6" line-data="	  $result = wp_update_post($newpost);">`wp_update_post`</SwmToken> with the prepared data. If the update fails, it returns an error. Otherwise, it logs the edit and returns true.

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

<SwmToken path="wp-includes/functions-post.php" pos="420:2:2" line-data="function wp_update_post($postarr = array()) {">`wp_update_post`</SwmToken> converts input to array if needed, fetches original post data, escapes it, and decides which categories to keep. It clears dates for drafts without explicit dates, merges data, and calls the appropriate insert function based on post type.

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
