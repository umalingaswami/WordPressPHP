---
title: Editing a post via XML-RPC
---
This document explains the flow of editing a post via XML-RPC. It covers user credential validation, permission verification for editing and publishing, fetching existing post data, preparing updated content and categories, and saving the changes. The flow receives user credentials, post ID, and new content as input and returns a success confirmation or error message.

```mermaid
flowchart TD
  node1["Editing a post via XML-RPC with user validation and post update
(Editing a post via XML-RPC with user validation and post update)"]:::HeadingStyle --> node2{"Are user credentials valid?
(Editing a post via XML-RPC with user validation and post update)"}:::HeadingStyle
  node2 -->|"No"| node3["Stop process"]
  node2 -->|"Yes"| node4{"Can user edit post?
(Editing a post via XML-RPC with user validation and post update)"}:::HeadingStyle
  node4 -->|"No"| node3
  node4 -->|"Yes"| node5{"Is publishing post?
(Editing a post via XML-RPC with user validation and post update)"}:::HeadingStyle
  node5 -->|"Yes"| node6{"Can user publish posts?
(Editing a post via XML-RPC with user validation and post update)"}:::HeadingStyle
  node6 -->|"No"| node3
  node6 -->|"Yes"| node7["Fetch current post data
(Editing a post via XML-RPC with user validation and post update)"]:::HeadingStyle
  node5 -->|"No (draft)"| node7
  node7 --> node8["Prepare post data
(Editing a post via XML-RPC with user validation and post update)"]:::HeadingStyle
  node8 --> node9["Update post with new data
(Editing a post via XML-RPC with user validation and post update)"]:::HeadingStyle
  node9 --> node10["Return success
(Editing a post via XML-RPC with user validation and post update)"]:::HeadingStyle

  click node1 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node2 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node4 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node5 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node6 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node7 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node8 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node9 goToHeading "Editing a post via XML-RPC with user validation and post update"
  click node10 goToHeading "Editing a post via XML-RPC with user validation and post update"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Editing a post via XML-RPC with user validation and post update

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start editing post"] --> node2{"Are user credentials valid?"}
    click node1 openCode "xmlrpc.php:579:581"
    node2 -->|"No"| node3["Return error: invalid login"]
    click node2 openCode "xmlrpc.php:591:593"
    node3 --> end1["End"]
    node2 -->|"Yes"| node4{"Can user edit post?"}
    click node4 openCode "xmlrpc.php:596:597"
    node4 -->|"No"| node5["Return error: no edit permission"]
    click node5 openCode "xmlrpc.php:596:597"
    node5 --> end1
    node4 -->|"Yes"| node6{"Is publishing post?"}
    node6 -->|"Yes"| node7{"Can user publish posts?"}
    click node7 openCode "xmlrpc.php:620:621"
    node7 -->|"No"| node8["Return error: no publish permission"]
    click node8 openCode "xmlrpc.php:620:621"
    node8 --> end1
    node7 -->|"Yes"| node9["Fetch current post data"]
    click node9 openCode "xmlrpc.php:599:601"
    node6 -->|"No (draft)"| node9
    node9 --> node10["Prepare post data"]
    click node10 openCode "xmlrpc.php:603:650"

    subgraph loop1["For each category name"]
        node10 --> node11["Convert category name to ID"]
        click node11 openCode "xmlrpc.php:609:612"
    end

    node10 --> node12["Update post with new data"]
    click node12 openCode "xmlrpc.php:653:654"
    node12 --> node13["Return success"]
    click node13 openCode "xmlrpc.php:660:661"

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start editing post"] --> node2{"Are user credentials valid?"}
%%     click node1 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:579:581"
%%     node2 -->|"No"| node3["Return error: invalid login"]
%%     click node2 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:591:593"
%%     node3 --> end1["End"]
%%     node2 -->|"Yes"| node4{"Can user edit post?"}
%%     click node4 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:596:597"
%%     node4 -->|"No"| node5["Return error: no edit permission"]
%%     click node5 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:596:597"
%%     node5 --> end1
%%     node4 -->|"Yes"| node6{"Is publishing post?"}
%%     node6 -->|"Yes"| node7{"Can user publish posts?"}
%%     click node7 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:620:621"
%%     node7 -->|"No"| node8["Return error: no publish permission"]
%%     click node8 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:620:621"
%%     node8 --> end1
%%     node7 -->|"Yes"| node9["Fetch current post data"]
%%     click node9 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:599:601"
%%     node6 -->|"No (draft)"| node9
%%     node9 --> node10["Prepare post data"]
%%     click node10 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:603:650"
%% 
%%     subgraph loop1["For each category name"]
%%         node10 --> node11["Convert category name to ID"]
%%         click node11 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:609:612"
%%     end
%% 
%%     node10 --> node12["Update post with new data"]
%%     click node12 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:653:654"
%%     node12 --> node13["Return success"]
%%     click node13 openCode "<SwmPath>[xmlrpc.php](xmlrpc.php)</SwmPath>:660:661"
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of editing a post via XML-RPC in <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken>, including user authentication, permission checks, post data preparation, and updating the post.

<SwmSnippet path="/xmlrpc.php" line="579">

---

Here in <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken>, we start by verifying the user's login and password. If that fails, we stop immediately. Then we set the current user context based on the login, which is needed for permission checks later on.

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

<SwmToken path="wp-includes/pluggable-functions.php" pos="7:2:2" line-data="function set_current_user($id, $name = &#39;&#39;) {">`set_current_user`</SwmToken> just forwards its parameters to <SwmToken path="wp-includes/pluggable-functions.php" pos="8:3:3" line-data="	return wp_set_current_user($id, $name);">`wp_set_current_user`</SwmToken> to set the current user context.

```hack
function set_current_user($id, $name = '') {
	return wp_set_current_user($id, $name);
}
```

---

</SwmSnippet>

<SwmSnippet path="/xmlrpc.php" line="596">

---

After setting the current user, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> checks if the user can edit the post. If not, it returns an error and stops.

```hack
	  if ( !current_user_can('edit_post', $post_ID) )
	    return new IXR_Error(401, 'Sorry, you can not edit this post.');

```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/capabilities.php" line="311">

---

<SwmToken path="wp-includes/capabilities.php" pos="311:2:2" line-data="function current_user_can($capability) {">`current_user_can`</SwmToken> grabs the current user and calls their <SwmToken path="wp-includes/capabilities.php" pos="320:12:12" line-data="	return call_user_func_array(array(&amp;$current_user, &#39;has_cap&#39;), $args);">`has_cap`</SwmToken> method to check the requested capability. If no user is set, it returns false.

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

After checking permissions, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> fetches the existing post data to update it. It converts category names to IDs and prepares the content, including merging any 'more' text.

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

<SwmToken path="wp-includes/functions-post.php" pos="389:2:2" line-data="function wp_get_single_post($postid = 0, $mode = OBJECT) {">`wp_get_single_post`</SwmToken> fetches the post and adds its categories by calling <SwmToken path="wp-includes/functions-post.php" pos="396:8:8" line-data="		$post-&gt;post_category = wp_get_post_cats(&#39;&#39;,$postid);">`wp_get_post_cats`</SwmToken>. It returns the post with categories included.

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

<SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> checks if the user can publish when publishing is requested. It sets comment and ping statuses, converts the date from ISO8601 to <SwmToken path="xmlrpc.php" pos="21:4:4" line-data="    &lt;engineName&gt;WordPress&lt;/engineName&gt;">`WordPress`</SwmToken> format, and prepares the post data array for updating.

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

After preparing the post data, <SwmToken path="xmlrpc.php" pos="579:3:3" line-data="	function mw_editPost($args) {">`mw_editPost`</SwmToken> calls <SwmToken path="xmlrpc.php" pos="653:6:6" line-data="	  $result = wp_update_post($newpost);">`wp_update_post`</SwmToken> to save changes. If it fails, it returns an error; otherwise, it logs the edit and returns true.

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

<SwmToken path="wp-includes/functions-post.php" pos="420:2:2" line-data="function wp_update_post($postarr = array()) {">`wp_update_post`</SwmToken> merges new data with the original post, updates categories only if provided, clears dates for drafts with default dates, and delegates to <SwmToken path="wp-includes/functions-post.php" pos="457:3:3" line-data="	return wp_insert_post($postarr);">`wp_insert_post`</SwmToken> or <SwmToken path="wp-includes/functions-post.php" pos="455:3:3" line-data="		return wp_insert_attachment($postarr);">`wp_insert_attachment`</SwmToken> depending on post type.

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
