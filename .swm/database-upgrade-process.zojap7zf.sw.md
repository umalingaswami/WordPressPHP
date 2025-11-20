---
title: Database upgrade process
---
This document describes the process of upgrading the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> database to the latest version to maintain system compatibility and functionality. The flow receives the current database version as input and outputs an updated database schema and data. The upgrade process includes checking the version, preparing default options, applying incremental upgrades, cleaning and normalizing data, migrating user metadata, refreshing URL rewrite rules, and updating the version to complete the upgrade.

```mermaid
flowchart TD
  node1["Executing the WordPress Database Upgrade Sequence
Start upgrade process
(Executing the WordPress Database Upgrade Sequence)"]:::HeadingStyle --> node2{"Is current DB version up-to-date?
(Executing the WordPress Database Upgrade Sequence)"}:::HeadingStyle
  node2 -->|"Yes"| node3["End - No upgrade needed
(Executing the WordPress Database Upgrade Sequence)"]:::HeadingStyle
  node2 -->|"No"| node4["Prepare for upgrade (guess version if unknown, populate options)
(Executing the WordPress Database Upgrade Sequence)"]:::HeadingStyle
  node4 --> node5["Run necessary incremental upgrades
(Executing the WordPress Database Upgrade Sequence)"]:::HeadingStyle
  node5 --> node6["Finalize upgrade (flush rewrite rules, update DB version)
(Executing the WordPress Database Upgrade Sequence)"]:::HeadingStyle
  node6 --> node3
  click node1 goToHeading "Executing the WordPress Database Upgrade Sequence"
  click node2 goToHeading "Executing the WordPress Database Upgrade Sequence"
  click node3 goToHeading "Executing the WordPress Database Upgrade Sequence"
  click node4 goToHeading "Executing the WordPress Database Upgrade Sequence"
  click node5 goToHeading "Executing the WordPress Database Upgrade Sequence"
  click node6 goToHeading "Executing the WordPress Database Upgrade Sequence"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% flowchart TD
%%   node1["Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence
%% Start upgrade process
%% (Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence)"]:::HeadingStyle --> node2{"Is current DB version <SwmToken path="wp-admin/upgrade-functions.php" pos="10:7:11" line-data="	// We are up-to-date.  Nothing to do.">`up-to-date`</SwmToken>?
%% (Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence)"}:::HeadingStyle
%%   node2 -->|"Yes"| node3["End - No upgrade needed
%% (Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence)"]:::HeadingStyle
%%   node2 -->|"No"| node4["Prepare for upgrade (guess version if unknown, populate options)
%% (Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence)"]:::HeadingStyle
%%   node4 --> node5["Run necessary incremental upgrades
%% (Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence)"]:::HeadingStyle
%%   node5 --> node6["Finalize upgrade (flush rewrite rules, update DB version)
%% (Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence)"]:::HeadingStyle
%%   node6 --> node3
%%   click node1 goToHeading "Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence"
%%   click node2 goToHeading "Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence"
%%   click node3 goToHeading "Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence"
%%   click node4 goToHeading "Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence"
%%   click node5 goToHeading "Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence"
%%   click node6 goToHeading "Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> Database Upgrade Sequence

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start upgrade process"] --> node2{"Is current DB version up-to-date?"}
    click node1 openCode "wp-admin/upgrade-functions.php:6:39"
    click node2 openCode "wp-admin/upgrade-functions.php:11:12"
    node2 -->|"Yes"| node3["End - No upgrade needed"]
    click node3 openCode "wp-admin/upgrade-functions.php:11:12"
    node2 -->|"No"| node4{"Is current DB version unknown?"}
    click node4 openCode "wp-admin/upgrade-functions.php:15:22"
    node4 -->|"Yes"| node5["Guess DB version based on template option"]
    click node5 openCode "wp-admin/upgrade-functions.php:18:21"
    node4 -->|"No"| node6["Use current DB version"]
    click node6 openCode "wp-admin/upgrade-functions.php:8:8"
    node5 --> node7["Populate default options"]
    click node7 openCode "wp-admin/upgrade-schema.php:153:248"
    node6 --> node7

    subgraph loop1["Run incremental upgrades based on current version"]
        node7 --> node8{"Is version < 2541?"}
        click node8 openCode "wp-admin/upgrade-functions.php:26:31"
        node8 -->|"Yes"| node9["Run upgrade_100, upgrade_101, upgrade_110"]
        click node9 openCode "wp-admin/upgrade-functions.php:27:31"
        node8 -->|"No"| node10{"Is version < 3308?"}
        click node10 openCode "wp-admin/upgrade-functions.php:33:34"
        node10 -->|"Yes"| node11["Run upgrade_130"]
        click node11 openCode "wp-admin/upgrade-functions.php:30:31"
        node10 -->|"No"| node12{"Is version < 3310?"}
        node12 -->|"Yes"| node13["Run upgrade_160"]
        click node13 openCode "wp-admin/upgrade-functions.php:242:327"
        node12 -->|"No"| node14["No more upgrades"]
    end

    node9 --> node10
    node11 --> node12
    node13 --> node14
    node14 --> node15["Flush rewrite rules"]
    click node15 openCode "wp-includes/classes.php:1437:1443"
    node15 --> node16["Update DB version to latest"]
    click node16 openCode "wp-admin/upgrade-functions.php:38:39"
    node16 --> node3
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start upgrade process"] --> node2{"Is current DB version <SwmToken path="wp-admin/upgrade-functions.php" pos="10:7:11" line-data="	// We are up-to-date.  Nothing to do.">`up-to-date`</SwmToken>?"}
%%     click node1 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:6:39"
%%     click node2 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:11:12"
%%     node2 -->|"Yes"| node3["End - No upgrade needed"]
%%     click node3 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:11:12"
%%     node2 -->|"No"| node4{"Is current DB version unknown?"}
%%     click node4 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:15:22"
%%     node4 -->|"Yes"| node5["Guess DB version based on template option"]
%%     click node5 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:18:21"
%%     node4 -->|"No"| node6["Use current DB version"]
%%     click node6 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:8:8"
%%     node5 --> node7["Populate default options"]
%%     click node7 openCode "<SwmPath>[wp-admin/upgrade-schema.php](wp-admin/upgrade-schema.php)</SwmPath>:153:248"
%%     node6 --> node7
%% 
%%     subgraph loop1["Run incremental upgrades based on current version"]
%%         node7 --> node8{"Is version < 2541?"}
%%         click node8 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:26:31"
%%         node8 -->|"Yes"| node9["Run <SwmToken path="wp-admin/upgrade-functions.php" pos="27:1:1" line-data="		upgrade_100();">`upgrade_100`</SwmToken>, <SwmToken path="wp-admin/upgrade-functions.php" pos="28:1:1" line-data="		upgrade_101();">`upgrade_101`</SwmToken>, <SwmToken path="wp-admin/upgrade-functions.php" pos="29:1:1" line-data="		upgrade_110();">`upgrade_110`</SwmToken>"]
%%         click node9 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:27:31"
%%         node8 -->|"No"| node10{"Is version < 3308?"}
%%         click node10 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:33:34"
%%         node10 -->|"Yes"| node11["Run <SwmToken path="wp-admin/upgrade-functions.php" pos="30:1:1" line-data="		upgrade_130();">`upgrade_130`</SwmToken>"]
%%         click node11 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:30:31"
%%         node10 -->|"No"| node12{"Is version < 3310?"}
%%         node12 -->|"Yes"| node13["Run <SwmToken path="wp-admin/upgrade-functions.php" pos="34:1:1" line-data="		upgrade_160();">`upgrade_160`</SwmToken>"]
%%         click node13 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:242:327"
%%         node12 -->|"No"| node14["No more upgrades"]
%%     end
%% 
%%     node9 --> node10
%%     node11 --> node12
%%     node13 --> node14
%%     node14 --> node15["Flush rewrite rules"]
%%     click node15 openCode "<SwmPath>[wp-includes/classes.php](wp-includes/classes.php)</SwmPath>:1437:1443"
%%     node15 --> node16["Update DB version to latest"]
%%     click node16 openCode "<SwmPath>[wp-admin/upgrade-functions.php](wp-admin/upgrade-functions.php)</SwmPath>:38:39"
%%     node16 --> node3
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section describes the process of executing the <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> database upgrade sequence to ensure the database schema and data are <SwmToken path="wp-admin/upgrade-functions.php" pos="10:7:11" line-data="	// We are up-to-date.  Nothing to do.">`up-to-date`</SwmToken> with the latest <SwmToken path="wp-admin/upgrade-schema.php" pos="158:15:15" line-data="	add_option(&#39;siteurl&#39;, $guessurl, __(&#39;WordPress web address&#39;));">`WordPress`</SwmToken> version.

<SwmSnippet path="/wp-admin/upgrade-functions.php" line="6">

---

The start of <SwmToken path="wp-admin/upgrade-functions.php" pos="6:2:2" line-data="function upgrade_all() {">`upgrade_all`</SwmToken> checks the DB version and guesses it if missing, then sets up default options to prep for upgrades.

```hack
function upgrade_all() {
	global $wp_current_db_version, $wp_db_version, $wp_rewrite;
	$wp_current_db_version = __get_option('db_version');

	// We are up-to-date.  Nothing to do.
	if ( $wp_db_version == $wp_current_db_version )
		return;

	// If the version is not set in the DB, try to guess the version.
	if ( empty($wp_current_db_version) ) {
		$wp_current_db_version = 0;

		// If the template option exists, we have 1.5.
		$template = __get_option('template');
		if ( !empty($template) )
			$wp_current_db_version = 2541;
	}
	
	populate_options();

	if ( $wp_current_db_version < 2541 ) {
		upgrade_100();
		upgrade_101();
		upgrade_110();
```

---

</SwmSnippet>

<SwmSnippet path="/wp-admin/upgrade-schema.php" line="153">

---

<SwmToken path="wp-admin/upgrade-schema.php" pos="153:2:2" line-data="function populate_options() {">`populate_options`</SwmToken> builds the base configuration by adding default options like site URL, blog name, email, and others. It guesses the site URL by checking HTTPS and stripping the admin path. It also handles PHP safe mode by adjusting upload paths and disables some options that aren't used anymore. It cleans up unused options and sets some large options not to autoload for performance.

```hack
function populate_options() {
	global $wpdb, $wp_db_version;

	$schema = ( isset($_SERVER['HTTPS']) && strtolower($_SERVER['HTTPS']) == 'on' ) ? 'https://' : 'http://';
	$guessurl = preg_replace('|/wp-admin/.*|i', '', $schema . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']);
	add_option('siteurl', $guessurl, __('WordPress web address'));
	add_option('blogname', __('My Weblog'), __('Blog title'));
	add_option('blogdescription', __('Just another WordPress weblog'), __('Short tagline'));
	add_option('new_users_can_blog', 0);
	add_option('users_can_register', 0);
	add_option('admin_email', 'you@example.com');
	add_option('start_of_week', 1);
	add_option('use_balanceTags', 0);
	add_option('use_smilies', 1);
	add_option('require_name_email', 1);
	add_option('comments_notify', 1);
	add_option('posts_per_rss', 10);
	add_option('rss_excerpt_length', 50);
	add_option('rss_use_excerpt', 0);
	add_option('mailserver_url', 'mail.example.com');
	add_option('mailserver_login', 'login@example.com');
	add_option('mailserver_pass', 'password');
	add_option('mailserver_port', 110);
	add_option('default_category', 1);
	add_option('default_comment_status', 'open');
	add_option('default_ping_status', 'open');
	add_option('default_pingback_flag', 1);
	add_option('default_post_edit_rows', 10);
	add_option('posts_per_page', 10);
	add_option('what_to_show', 'posts');
	add_option('date_format', __('F j, Y'));
	add_option('time_format', __('g:i a'));
	add_option('links_updated_date_format', __('F j, Y g:i a'));
	add_option('links_recently_updated_prepend', '<em>');
	add_option('links_recently_updated_append', '</em>');
	add_option('links_recently_updated_time', 120);
	add_option('comment_moderation', 0);
	add_option('moderation_notify', 1);
	add_option('permalink_structure');
	add_option('gzipcompression', 0);
	add_option('hack_file', 0);
	add_option('blog_charset', 'UTF-8');
	add_option('moderation_keys');
	add_option('active_plugins');
	add_option('home', $guessurl);
	// in case it is set, but blank, update "home"
	if ( !__get_option('home') ) update_option('home', $guessurl);
	add_option('category_base');
	add_option('ping_sites', 'http://rpc.pingomatic.com/');
	add_option('advanced_edit', 0);
	add_option('comment_max_links', 2);
	add_option('gmt_offset', date('Z') / 3600);
	// 1.5
	add_option('default_email_category', 1, __('Posts by email go to this category'));
	add_option('recently_edited');
	add_option('use_linksupdate', 0);
	add_option('template', 'default');
	add_option('stylesheet', 'default');
	add_option('comment_whitelist', 1);
	add_option('page_uris');
	add_option('blacklist_keys');
	add_option('comment_registration', 0);
	add_option('open_proxy_check', 0);
	add_option('rss_language', 'en');
	add_option('html_type', 'text/html');
	// 1.5.1
	add_option('use_trackback', 0);
	// 2.0
	add_option('default_role', 'subscriber');
	add_option('rich_editing', 'true');
	add_option('db_version', $wp_db_version);
	// 2.0.1
	if ( ini_get('safe_mode') ) {
		// Safe mode screws up mkdir(), so we must use a flat structure.
		add_option('uploads_use_yearmonth_folders', 0);
		add_option('upload_path', 'wp-content');
	} else {
		add_option('uploads_use_yearmonth_folders', 1);
		add_option('upload_path', 'wp-content/uploads');
	}
	
	// 2.0.3
	add_option('secret', md5(uniqid(microtime())));

	// Delete unused options
	$unusedoptions = array ('blodotgsping_url', 'bodyterminator', 'emailtestonly', 'phoneemail_separator', 'smilies_directory', 'subjectprefix', 'use_bbcode', 'use_blodotgsping', 'use_phoneemail', 'use_quicktags', 'use_weblogsping', 'weblogs_cache_file', 'use_preview', 'use_htmltrans', 'smilies_directory', 'fileupload_allowedusers', 'use_phoneemail', 'default_post_status', 'default_post_category', 'archive_mode', 'time_difference', 'links_minadminlevel', 'links_use_adminlevels', 'links_rating_type', 'links_rating_char', 'links_rating_ignore_zero', 'links_rating_single_image', 'links_rating_image0', 'links_rating_image1', 'links_rating_image2', 'links_rating_image3', 'links_rating_image4', 'links_rating_image5', 'links_rating_image6', 'links_rating_image7', 'links_rating_image8', 'links_rating_image9', 'weblogs_cacheminutes', 'comment_allowed_tags', 'search_engine_friendly_urls', 'default_geourl_lat', 'default_geourl_lon', 'use_default_geourl', 'weblogs_xml_url', 'new_users_can_blog');
	foreach ($unusedoptions as $option) :
		delete_option($option);
	endforeach;

	// Set up a few options not to load by default
	$fatoptions = array( 'moderation_keys', 'recently_edited', 'blacklist_keys' );
	foreach ($fatoptions as $fatoption) :
		$wpdb->query("UPDATE $wpdb->options SET `autoload` = 'no' WHERE option_name = '$fatoption'");
	endforeach;
}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-admin/upgrade-functions.php" line="30">

---

Back in <SwmToken path="wp-admin/upgrade-functions.php" pos="6:2:2" line-data="function upgrade_all() {">`upgrade_all`</SwmToken>, after <SwmToken path="wp-admin/upgrade-functions.php" pos="24:1:1" line-data="	populate_options();">`populate_options`</SwmToken> finishes, we call <SwmToken path="wp-admin/upgrade-functions.php" pos="30:1:1" line-data="		upgrade_130();">`upgrade_130`</SwmToken> to clean up data by removing extra slashes, update options format, and drop obsolete tables. This keeps the database consistent for the next upgrade steps.

```hack
		upgrade_130();
	}
	
	if ( $wp_current_db_version < 3308 )
```

---

</SwmSnippet>

<SwmSnippet path="/wp-admin/upgrade-functions.php" line="165">

---

<SwmToken path="wp-admin/upgrade-functions.php" pos="165:2:2" line-data="function upgrade_130() {">`upgrade_130`</SwmToken> cleans up data by removing extra slashes from posts, comments, and links. It updates the <SwmToken path="wp-admin/upgrade-functions.php" pos="204:13:13" line-data="    // The &quot;paged&quot; option for what_to_show is no more.">`what_to_show`</SwmToken> option to a supported value, converts active plugins to an array format, drops obsolete option-related tables, normalizes comment types, removes duplicate options, and resets the site theme.

```hack
function upgrade_130() {
    global $wpdb, $table_prefix;

    // Remove extraneous backslashes.
	$posts = $wpdb->get_results("SELECT ID, post_title, post_content, post_excerpt, guid, post_date, post_name, post_status, post_author FROM $wpdb->posts");
	if ($posts) {
		foreach($posts as $post) {
            $post_content = addslashes(deslash($post->post_content));
            $post_title = addslashes(deslash($post->post_title));
            $post_excerpt = addslashes(deslash($post->post_excerpt));
			if ( empty($post->guid) )
				$guid = get_permalink($post->ID);
			else
				$guid = $post->guid;

            $wpdb->query("UPDATE $wpdb->posts SET post_title = '$post_title', post_content = '$post_content', post_excerpt = '$post_excerpt', guid = '$guid' WHERE ID = '$post->ID'");
		}
	}

    // Remove extraneous backslashes.
	$comments = $wpdb->get_results("SELECT comment_ID, comment_author, comment_content FROM $wpdb->comments");
	if ($comments) {
		foreach($comments as $comment) {
            $comment_content = addslashes(deslash($comment->comment_content));
            $comment_author = addslashes(deslash($comment->comment_author));
            $wpdb->query("UPDATE $wpdb->comments SET comment_content = '$comment_content', comment_author = '$comment_author' WHERE comment_ID = '$comment->comment_ID'");
		}
	}

    // Remove extraneous backslashes.
	$links = $wpdb->get_results("SELECT link_id, link_name, link_description FROM $wpdb->links");
	if ($links) {
		foreach($links as $link) {
            $link_name = addslashes(deslash($link->link_name));
            $link_description = addslashes(deslash($link->link_description));
            $wpdb->query("UPDATE $wpdb->links SET link_name = '$link_name', link_description = '$link_description' WHERE link_id = '$link->link_id'");
		}
	}

    // The "paged" option for what_to_show is no more.
    if ($wpdb->get_var("SELECT option_value FROM $wpdb->options WHERE option_name = 'what_to_show'") == 'paged') {
        $wpdb->query("UPDATE $wpdb->options SET option_value = 'posts' WHERE option_name = 'what_to_show'");
    }

		$active_plugins = __get_option('active_plugins');

		// If plugins are not stored in an array, they're stored in the old
		// newline separated format.  Convert to new format.
		if ( !is_array( $active_plugins ) ) {
			$active_plugins = explode("\n", trim($active_plugins));
			update_option('active_plugins', $active_plugins);
		}

	// Obsolete tables
	$wpdb->query('DROP TABLE IF EXISTS ' . $table_prefix . 'optionvalues');
	$wpdb->query('DROP TABLE IF EXISTS ' . $table_prefix . 'optiontypes');
	$wpdb->query('DROP TABLE IF EXISTS ' . $table_prefix . 'optiongroups');
	$wpdb->query('DROP TABLE IF EXISTS ' . $table_prefix . 'optiongroup_options');

	// Update comments table to use comment_type
	$wpdb->query("UPDATE $wpdb->comments SET comment_type='trackback', comment_content = REPLACE(comment_content, '<trackback />', '') WHERE comment_content LIKE '<trackback />%'");
	$wpdb->query("UPDATE $wpdb->comments SET comment_type='pingback', comment_content = REPLACE(comment_content, '<pingback />', '') WHERE comment_content LIKE '<pingback />%'");

	// Some versions have multiple duplicate option_name rows with the same values
	$options = $wpdb->get_results("SELECT option_name, COUNT(option_name) AS dupes FROM `$wpdb->options` GROUP BY option_name");
	foreach ( $options as $option ) {
		if ( 1 != $option->dupes ) { // Could this be done in the query?
			$limit = $option->dupes - 1;
			$dupe_ids = $wpdb->get_col("SELECT option_id FROM $wpdb->options WHERE option_name = '$option->option_name' LIMIT $limit");
			$dupe_ids = join($dupe_ids, ',');
			$wpdb->query("DELETE FROM $wpdb->options WHERE option_id IN ($dupe_ids)");
		}
	}

	make_site_theme();
}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-admin/upgrade-functions.php" line="34">

---

After cleaning data, <SwmToken path="wp-admin/upgrade-functions.php" pos="6:2:2" line-data="function upgrade_all() {">`upgrade_all`</SwmToken> calls <SwmToken path="wp-admin/upgrade-functions.php" pos="34:1:1" line-data="		upgrade_160();">`upgrade_160`</SwmToken> to migrate user metadata, reset roles, and fix counts.

```hack
		upgrade_160();

```

---

</SwmSnippet>

<SwmSnippet path="/wp-admin/upgrade-functions.php" line="242">

---

<SwmToken path="wp-admin/upgrade-functions.php" pos="242:2:2" line-data="function upgrade_160() {">`upgrade_160`</SwmToken> migrates old user fields into usermeta entries, resets user roles if needed, drops old user columns, recalculates category post counts, updates comment counts on posts, and fixes attachment post statuses and mime types for compatibility.

```hack
function upgrade_160() {
	global $wpdb, $table_prefix, $wp_current_db_version;

	populate_roles_160();

	$users = $wpdb->get_results("SELECT * FROM $wpdb->users");
	foreach ( $users as $user ) :
		if ( !empty( $user->user_firstname ) )
			update_usermeta( $user->ID, 'first_name', $wpdb->escape($user->user_firstname) );
		if ( !empty( $user->user_lastname ) )
			update_usermeta( $user->ID, 'last_name', $wpdb->escape($user->user_lastname) );
		if ( !empty( $user->user_nickname ) )
			update_usermeta( $user->ID, 'nickname', $wpdb->escape($user->user_nickname) );
		if ( !empty( $user->user_level ) )
			update_usermeta( $user->ID, $table_prefix . 'user_level', $user->user_level );
		if ( !empty( $user->user_icq ) )
			update_usermeta( $user->ID, 'icq', $wpdb->escape($user->user_icq) );
		if ( !empty( $user->user_aim ) )
			update_usermeta( $user->ID, 'aim', $wpdb->escape($user->user_aim) );
		if ( !empty( $user->user_msn ) )
			update_usermeta( $user->ID, 'msn', $wpdb->escape($user->user_msn) );
		if ( !empty( $user->user_yim ) )
			update_usermeta( $user->ID, 'yim', $wpdb->escape($user->user_icq) );
		if ( !empty( $user->user_description ) )
			update_usermeta( $user->ID, 'description', $wpdb->escape($user->user_description) );

		if ( isset( $user->user_idmode ) ):
			$idmode = $user->user_idmode;
			if ($idmode == 'nickname') $id = $user->user_nickname;
			if ($idmode == 'login') $id = $user->user_login;
			if ($idmode == 'firstname') $id = $user->user_firstname;
			if ($idmode == 'lastname') $id = $user->user_lastname;
			if ($idmode == 'namefl') $id = $user->user_firstname.' '.$user->user_lastname;
			if ($idmode == 'namelf') $id = $user->user_lastname.' '.$user->user_firstname;
			if (!$idmode) $id = $user->user_nickname;
			$id = $wpdb->escape( $id );
			$wpdb->query("UPDATE $wpdb->users SET display_name = '$id' WHERE ID = '$user->ID'");
		endif;
		
		// FIXME: RESET_CAPS is temporary code to reset roles and caps if flag is set.
		$caps = get_usermeta( $user->ID, $table_prefix . 'capabilities');
		if ( empty($caps) || defined('RESET_CAPS') ) {
			$level = get_usermeta($user->ID, $table_prefix . 'user_level');
			$role = translate_level_to_role($level);
			update_usermeta( $user->ID, $table_prefix . 'capabilities', array($role => true) );
		}
			
	endforeach;
	$old_user_fields = array( 'user_firstname', 'user_lastname', 'user_icq', 'user_aim', 'user_msn', 'user_yim', 'user_idmode', 'user_ip', 'user_domain', 'user_browser', 'user_description', 'user_nickname', 'user_level' );
	$wpdb->hide_errors();
	foreach ( $old_user_fields as $old )
		$wpdb->query("ALTER TABLE $wpdb->users DROP $old");
	$wpdb->show_errors();
	
	if ( 0 == $wpdb->get_var("SELECT SUM(category_count) FROM $wpdb->categories") ) { // Create counts
		$categories = $wpdb->get_col("SELECT cat_ID FROM $wpdb->categories");
		foreach ( $categories as $cat_id ) {
			$count = $wpdb->get_var("SELECT COUNT(*) FROM $wpdb->post2cat, $wpdb->posts WHERE $wpdb->posts.ID=$wpdb->post2cat.post_id AND post_status='publish' AND category_id = '$cat_id'");
			$wpdb->query("UPDATE $wpdb->categories SET category_count = '$count' WHERE cat_ID = '$cat_id'");
		}
	}

	// populate comment_count field of posts table
	$comments = $wpdb->get_results( "SELECT comment_post_ID, COUNT(*) as c FROM $wpdb->comments WHERE comment_approved = '1' GROUP BY comment_post_ID" );
	if( is_array( $comments ) ) {
		foreach ($comments as $comment) {
			$wpdb->query( "UPDATE $wpdb->posts SET comment_count = $comment->c WHERE ID = '$comment->comment_post_ID'" );
		}
	}

	// Some alpha versions used a post status of object instead of attachment and put
	// the mime type in post_type instead of post_mime_type.
	if ( $wp_current_db_version > 2541 && $wp_current_db_version <= 3091 ) {
		$objects = $wpdb->get_results("SELECT ID, post_type FROM $wpdb->posts WHERE post_status = 'object'");
		foreach ($objects as $object) {
			$wpdb->query("UPDATE $wpdb->posts SET post_status = 'attachment',
			post_mime_type = '$object->post_type',
			post_type = ''
			WHERE ID = $object->ID");
			
			$meta = get_post_meta($object->ID, 'imagedata', true);
			if ( ! empty($meta['file']) )
				add_post_meta($object->ID, '_wp_attached_file', $meta['file']);
		}
	}
}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-admin/upgrade-functions.php" line="36">

---

Back in <SwmToken path="wp-admin/upgrade-functions.php" pos="6:2:2" line-data="function upgrade_all() {">`upgrade_all`</SwmToken>, after <SwmToken path="wp-admin/upgrade-functions.php" pos="34:1:1" line-data="		upgrade_160();">`upgrade_160`</SwmToken> finishes, we flush rewrite rules to regenerate URL rewriting structures and then update the database version option to mark the upgrade complete.

```hack
	$wp_rewrite->flush_rules();
	
	update_option('db_version', $wp_db_version);
}
```

---

</SwmSnippet>

<SwmSnippet path="/wp-includes/classes.php" line="1437">

---

<SwmToken path="wp-includes/classes.php" pos="1437:3:3" line-data="	function flush_rules() {">`flush_rules`</SwmToken> regenerates rewrite rules by first creating page rules, deleting old rules from the DB, rebuilding rules in memory, and saving them if the save function exists.

```hack
	function flush_rules() {
		generate_page_rewrite_rules();
		delete_option('rewrite_rules');
		$this->wp_rewrite_rules();
		if ( function_exists('save_mod_rewrite_rules') )
			save_mod_rewrite_rules();
	}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBV29yZFByZXNzUEhQJTNBJTNBdW1hbGluZ2Fzd2FtaQ==" repo-name="WordPressPHP"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
