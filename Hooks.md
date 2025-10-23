# Available Hooks

This document lists all available hooks in the taro-sitemap plugin. These hooks allow you to customize the plugin's behavior without modifying the core code.

## Filter Hooks

### tsmap_news_sitemap_query_args

Filters the query arguments for news sitemap.

#### Parameters

- `$args` (array) - Query arguments array
- `$type` (string) - Hook type

#### Return

- (array) Filtered query arguments

#### Example

```php
// Include only posts from a specific category in the news sitemap
add_filter( 'tsmap_news_sitemap_query_args', function( $args, $type ) {
    $args['cat'] = 5; // Only include posts from category ID 5
    return $args;
}, 10, 2 );
```

### tsmap_news_sitemap_per_page

Filters the maximum number of posts per page in news sitemap.

#### Parameters

- `$per_page` (int) - Maximum number of posts per page (default: 1000)

#### Return

- (int) Filtered maximum number of posts per page

#### Example

```php
// Limit the number of posts per page in news sitemap
add_filter( 'tsmap_news_sitemap_per_page', function( $per_page ) {
    return 500; // Limit to 500 posts per page
}, 10, 1 );
```

### tsmap_news_name

Filters the news publication name used in news sitemap.

#### Parameters

- `$name` (string) - Default publication name (site title)

#### Return

- (string) Filtered publication name

#### Example

```php
// Change the publication name in news sitemap
add_filter( 'tsmap_news_name', function( $name ) {
    return 'My News Publication';
}, 10, 1 );
```

### tsmap_post_index_query_where

Filters the WHERE clauses for post index query in sitemap.

#### Parameters

- `$where_clauses` (array) - Array of WHERE clauses
- `$post_types` (string[]) - Array of post types

#### Return

- (array) Filtered WHERE clauses

#### Example

```php
// Exclude posts with specific IDs from sitemap
add_filter( 'tsmap_post_index_query_where', function( $where_clauses, $post_types ) {
    $where_clauses[] = "ID NOT IN (1, 2, 3)";
    return $where_clauses;
}, 10, 2 );
```

### tsmap_seo_post_types_selection

Filters the list of post types available for selection in settings.

#### Parameters

- `$post_types` (array) - Array of post type objects with 'value' and 'label' keys
- `$context` (string) - Context where the filter is being applied

#### Return

- (array) Filtered post types array

#### Example

```php
// Add a custom post type to the selection
add_filter( 'tsmap_seo_post_types_selection', function( $post_types, $context ) {
    if ( 'sitemap' === $context ) {
        $post_types[] = [
            'value' => 'my_custom_post_type',
            'label' => 'My Custom Post Type'
        ];
    }
    return $post_types;
}, 10, 2 );
```

### tsmap_seo_taxonomies_selection

Filters the list of taxonomies available for selection in settings.

#### Parameters

- `$taxonomies` (array) - Array of taxonomy objects with 'value' and 'label' keys

#### Return

- (array) Filtered taxonomies array

#### Example

```php
// Add a custom taxonomy to the selection
add_filter( 'tsmap_seo_taxonomies_selection', function( $taxonomies ) {
    $taxonomies[] = [
        'value' => 'my_custom_taxonomy',
        'label' => 'My Custom Taxonomy'
    ];
    return $taxonomies;
}, 10, 1 );
```

### tsmap_has_term_meta

Filters the list of taxonomies that should have term meta fields.

#### Parameters

- `$taxonomies` (string[]) - Array of taxonomy names

#### Return

- (string[]) Filtered array of taxonomy names

#### Example

```php
// Add custom taxonomy to term meta
add_filter( 'tsmap_has_term_meta', function( $taxonomies ) {
    $taxonomies[] = 'my_custom_taxonomy';
    return $taxonomies;
}, 10, 1 );
```

### tsmap_term_meta_fields

Filters the fields to display in the term meta box.

#### Parameters

- `$fields` (array) - Array of fields (label => HTML)
- `$term` (WP_Term) - Current term object

#### Return

- (array) Filtered array of fields

#### Example

```php
// Add custom field to term meta box
add_filter( 'tsmap_term_meta_fields', function( $fields, $term ) {
    $fields['My Custom Field'] = '<input type="text" name="my_custom_field" value="' . esc_attr( get_term_meta( $term->term_id, 'my_custom_field', true ) ) . '" />';
    return $fields;
}, 10, 2 );
```

### tsmap_has_meta_box

Filters whether a post type should have SEO meta boxes.

#### Parameters

- `$has_meta_box` (bool) - Whether the post type has meta boxes (default: false)
- `$post_type` (string) - Post type name

#### Return

- (bool) Whether the post type should have SEO meta boxes

#### Example

```php
// Add meta box to custom post type
add_filter( 'tsmap_has_meta_box', function( $has_meta_box, $post_type ) {
    if ( 'my_custom_post_type' === $post_type ) {
        return true;
    }
    return $has_meta_box;
}, 10, 2 );
```

### tsmap_sitemap_indices

Filters the list of sitemap indices.

#### Parameters

- `$indices` (array) - Array of sitemap indices

#### Return

- (array) Filtered array of sitemap indices

#### Example

```php
// Add custom sitemap index
add_filter( 'tsmap_sitemap_indices', function( $indices ) {
    $indices[] = 'my_custom_sitemap';
    return $indices;
}, 10, 1 );
```

### tsmap_sitemap_urls

Filters the list of sitemap URLs to be included in robots.txt.

#### Parameters

- `$urls` (array) - Array of sitemap URLs

#### Return

- (array) Filtered array of sitemap URLs

#### Example

```php
// Add custom sitemap URL to robots.txt
add_filter( 'tsmap_sitemap_urls', function( $urls ) {
    $urls[] = home_url( 'my-custom-sitemap.xml' );
    return $urls;
}, 10, 1 );
```

### tsmap_posts_sitemap_query_args

**[New in 2.4.0]** Filters the WP_Query arguments for posts sitemap.

#### Parameters

- `$args` (array) - WP_Query arguments array

#### Return

- (array) Filtered query arguments

#### Example

```php
// Exclude posts from specific categories
add_filter( 'tsmap_posts_sitemap_query_args', function( $args ) {
    $args['tax_query'] = [
        [
            'taxonomy' => 'category',
            'field'    => 'slug',
            'terms'    => ['gravure', 'idol', 'otonano-entame'],
            'operator' => 'NOT IN',
        ],
    ];
    return $args;
}, 10, 1 );
```

### tsmap_sitemap_results

Filters the database results for sitemap entries.

#### Parameters

- `$results` (array) - Array of post objects from database query
- `$type` (string) - Sitemap type (e.g., 'map')
- `$target_name` (string) - Target name (e.g., 'post')
- `$year` (int) - Year for the current sitemap
- `$month` (int) - Month for the current sitemap

#### Return

- (array) Filtered results

#### Example

```php
// Exclude specific posts from sitemap
add_filter( 'tsmap_sitemap_results', function( $results, $type, $target_name, $year, $month ) {
    return array_filter( $results, function( $post ) {
        return ! in_array( $post->ID, [1, 2, 3] );
    });
}, 10, 5 );
```

### tsmap_taxonomy_sitemap_results

**[New in 2.4.0]** Filters the taxonomy results for sitemap entries.

#### Parameters

- `$results` (object[]) - Array of term objects from database query
- `$type` (string) - Sitemap type (e.g., 'map')
- `$target_name` (string) - Target name (e.g., 'taxonomy')

#### Return

- (array) Filtered results

#### Example

```php
// Exclude specific terms from taxonomy sitemap
add_filter( 'tsmap_taxonomy_sitemap_results', function( $results, $type, $target_name ) {
    return array_values( array_filter( $results, function( $term ) {
        // Exclude gravure and its child categories
        return ! in_array( $term->slug, ['gravure', 'idol', 'otonano-entame'] );
    }));
}, 10, 3 );
```

### tsmap_attachment_query_join

Filters the JOIN clause for attachment sitemap query.

#### Parameters

- `$join_clause` (string) - JOIN clause for the SQL query

#### Return

- (string) Filtered JOIN clause

#### Example

```php
// Add custom JOIN clause to attachment query
add_filter( 'tsmap_attachment_query_join', function( $join_clause ) {
    return $join_clause . " LEFT JOIN {$wpdb->postmeta} AS pm ON p1.ID = pm.post_id ";
}, 10, 1 );
```

### tsmap_attachment_query_where

Filters the WHERE clause for attachment sitemap query.

#### Parameters

- `$where_clause` (string) - WHERE clause for the SQL query

#### Return

- (string) Filtered WHERE clause

#### Example

```php
// Add custom WHERE clause to attachment query
add_filter( 'tsmap_attachment_query_where', function( $where_clause ) {
    return $where_clause . " AND p1.post_author > 0 ";
}, 10, 1 );
```

### tsmap_news_lang

Filters the language code used in news sitemap.

#### Parameters

- `$language` (string) - Language code (e.g., 'en', 'ja')

#### Return

- (string) Filtered language code

#### Example

```php
// Change language code in news sitemap
add_filter( 'tsmap_news_lang', function( $language ) {
    return 'en-US';
}, 10, 1 );
```

### tsmap_post_description_max_length

Filters the maximum length for post descriptions.

#### Parameters

- `$max_length` (int) - Maximum character length for post descriptions (default: 140)

#### Return

- (int) Filtered maximum length

#### Example

```php
// Change maximum description length
add_filter( 'tsmap_post_description_max_length', function( $max_length ) {
    return 160; // Set to 160 characters
}, 10, 1 );
```

### tsmap_post_description_key

Filters the meta key used to store post descriptions.

#### Parameters

- `$meta_key` (string) - Meta key for post descriptions (default: '_description')

#### Return

- (string) Filtered meta key

#### Example

```php
// Change meta key for post descriptions
add_filter( 'tsmap_post_description_key', function( $meta_key ) {
    return '_my_custom_description';
}, 10, 1 );
```

### tsmap_noindex_key

Filters the meta key used to store post noindex status.

#### Parameters

- `$meta_key` (string) - Meta key for post noindex status (default: '_noindex')

#### Return

- (string) Filtered meta key

#### Example

```php
// Change meta key for post noindex status
add_filter( 'tsmap_noindex_key', function( $meta_key ) {
    return '_my_custom_noindex';
}, 10, 1 );
```

### tsmap_archive_count

Filters the current page number used for archive noindex determination.

#### Parameters

- `$paged` (int) - Current page number from query var 'paged'

#### Return

- (int) Filtered page number

#### Example

```php
// Modify page number for archive noindex determination
add_filter( 'tsmap_archive_count', function( $paged ) {
    return $paged + 1; // Increase page number by 1
}, 10, 1 );
```

### tsmap_auto_description_length

Filters the maximum length for automatically generated descriptions.

#### Parameters

- `$length` (int) - Maximum character length for descriptions (default: 140)

#### Return

- (int) Filtered maximum length

#### Example

```php
// Change maximum auto description length
add_filter( 'tsmap_auto_description_length', function( $length ) {
    return 200; // Set to 200 characters
}, 10, 1 );
```

### tsmap_meta_desc

Filters the meta description before output.

#### Parameters

- `$description` (string) - The description text

#### Return

- (string) Filtered description

#### Example

```php
// Modify meta description
add_filter( 'tsmap_meta_desc', function( $description ) {
    return $description . ' - My Website';
}, 10, 1 );
```

### tsmap_json_ld

Filters the JSON-LD structured data array.

#### Parameters

- `$json_lds` (array) - Array of JSON-LD structured data

#### Return

- (array) Filtered JSON-LD array

#### Example

```php
// Add custom JSON-LD structured data
add_filter( 'tsmap_json_ld', function( $json_lds ) {
    $json_lds[] = [
        '@context' => 'http://schema.org',
        '@type' => 'WebSite',
        'name' => get_bloginfo( 'name' ),
        'url' => home_url(),
    ];
    return $json_lds;
}, 10, 1 );
```

### tsmap_json_ld_article_type

Filters the article type for JSON-LD structured data.

#### Parameters

- `$type` (string) - Article type (default: 'Article')
- `$post` (WP_Post) - Post object

#### Return

- (string) Filtered article type

#### Example

```php
// Change article type for specific post types
add_filter( 'tsmap_json_ld_article_type', function( $type, $post ) {
    if ( 'product' === $post->post_type ) {
        return 'Product';
    }
    return $type;
}, 10, 2 );
```

### tsmap_json_ld_publisher_structure

Filters the publisher structure for JSON-LD structured data.

#### Parameters

- `$publisher` (array) - Publisher structure
- `$post` (WP_Post) - Post object

#### Return

- (array) Filtered publisher structure

#### Example

```php
// Modify publisher structure
add_filter( 'tsmap_json_ld_publisher_structure', function( $publisher, $post ) {
    $publisher['logo'] = 'https://example.com/logo.png';
    return $publisher;
}, 10, 2 );
```

### tsmap_ogp_image

Filters the image URL used for OGP tags.

#### Parameters

- `$image` (string) - Image URL

#### Return

- (string) Filtered image URL

#### Example

```php
// Set default OGP image if none is provided
add_filter( 'tsmap_ogp_image', function( $image ) {
    if ( empty( $image ) ) {
        return 'https://example.com/default-ogp-image.jpg';
    }
    return $image;
}, 10, 1 );
```

### tsmap_ogp

Filters the OGP tags before output.

#### Parameters

- `$ogp` (array) - Array of OGP tags (key => value)

#### Return

- (array) Filtered OGP tags

#### Example

```php
// Add custom OGP tags
add_filter( 'tsmap_ogp', function( $ogp ) {
    $ogp['og:video'] = 'https://example.com/video.mp4';
    return $ogp;
}, 10, 1 );
```

### tsmap_canonical_archive_url

Filters the canonical URL for archive pages.

#### Parameters

- `$canonical` (string) - Canonical URL for the archive page

#### Return

- (string) Filtered canonical URL

#### Example

```php
// Modify canonical URL for category archives
add_filter( 'tsmap_canonical_archive_url', function( $canonical ) {
    if ( is_category() ) {
        $category = get_queried_object();
        if ( $category->parent ) {
            // Use parent category URL as canonical
            return get_category_link( $category->parent );
        }
    }
    return $canonical;
}, 10, 1 );
```

### tsmap_noindex_term_meta_key

Filters the meta key used to store term noindex status.

#### Parameters

- `$meta_key` (string) - Meta key for term noindex status (default: 'noindex')

#### Return

- (string) Filtered meta key

#### Example

```php
// Change meta key for term noindex status
add_filter( 'tsmap_noindex_term_meta_key', function( $meta_key ) {
    return 'my_custom_noindex';
}, 10, 1 );
```

### tsmap_sitmap_stylesheet_url

Filters the stylesheet URL for sitemap styles.

#### Parameters

- `$url` (string) - Stylesheet URL
- `$style_name` (string) - Style name

#### Return

- (string) Filtered stylesheet URL

#### Example

```php
// Change stylesheet URL for specific style
add_filter( 'tsmap_sitmap_stylesheet_url', function( $url, $style_name ) {
    if ( 'map' === $style_name ) {
        return get_template_directory_uri() . '/assets/css/sitemap-style.css';
    }
    return $url;
}, 10, 2 );
```

## Action Hooks

### tsmap_pre_sitemap

Action fired before sitemap output begins.

#### Parameters

- `$type` (string) - Sitemap type (e.g., 'map', 'index')
- `$target_name` (string) - Target name (post type, taxonomy name, etc.)

#### Example

```php
// Send custom headers before sitemap output
add_action( 'tsmap_pre_sitemap', function( $type, $target_name ) {
    if ( 'map' === $type && 'post' === $target_name ) {
        header( 'X-Custom-Header: Value' );
    }
}, 10, 2 );
```

### tsmap_before_sitemap

Action fired after opening the sitemap tag but before items.

#### Parameters

- `$type` (string) - Sitemap type (e.g., 'map', 'index')
- `$target_name` (string) - Target name (post type, taxonomy name, etc.)

#### Example

```php
// Add custom XML before sitemap items
add_action( 'tsmap_before_sitemap', function( $type, $target_name ) {
    if ( 'map' === $type ) {
        echo "<!-- Custom comment before items -->\n";
    }
}, 10, 2 );
```

### tsmap_sitemap_item

Action fired for each sitemap item.

#### Parameters

- `$type` (string) - Sitemap type (e.g., 'map', 'index')
- `$target_name` (string) - Target name (post type, taxonomy name, etc.)

#### Example

```php
// Add custom XML to each sitemap item
add_action( 'tsmap_sitemap_item', function( $type, $target_name ) {
    if ( 'map' === $type && 'post' === $target_name ) {
        echo "<custom:tag>Custom value</custom:tag>\n";
    }
}, 10, 2 );
```

### tsmap_after_sitemap

Action fired after all sitemap items but before closing the sitemap tag.

#### Parameters

- `$type` (string) - Sitemap type (e.g., 'map', 'index')
- `$target_name` (string) - Target name (post type, taxonomy name, etc.)

#### Example

```php
// Add custom XML after sitemap items
add_action( 'tsmap_after_sitemap', function( $type, $target_name ) {
    if ( 'map' === $type ) {
        echo "<!-- Custom comment after items -->\n";
    }
}, 10, 2 );
```

### tsmap_save_term_meta

Action fired when term meta is being saved.

#### Parameters

- `$term_id` (int) - Term ID
- `$taxonomy` (string) - Taxonomy name

#### Example

```php
// Save custom term meta
add_action( 'tsmap_save_term_meta', function( $term_id, $taxonomy ) {
    if ( isset( $_POST['my_custom_field'] ) ) {
        update_term_meta( $term_id, 'my_custom_field', sanitize_text_field( $_POST['my_custom_field'] ) );
    }
}, 10, 2 );
```

### tsmap_save_post_meta

Action fired when post meta is being saved.

#### Parameters

- `$post` (WP_Post) - Post object

#### Example

```php
// Save custom post meta
add_action( 'tsmap_save_post_meta', function( $post ) {
    if ( isset( $_POST['my_custom_field'] ) ) {
        update_post_meta( $post->ID, 'my_custom_field', sanitize_text_field( $_POST['my_custom_field'] ) );
    }
}, 10, 1 );
```

### tsmap_do_meta_box

Action fired when rendering the SEO meta box for a post.

#### Parameters

- `$post` (WP_Post) - Post object

#### Example

```php
// Add custom field to SEO meta box
add_action( 'tsmap_do_meta_box', function( $post ) {
    $value = get_post_meta( $post->ID, 'my_custom_field', true );
    ?>
    <p>
        <label>
            Custom Field:
            <input type="text" name="my_custom_field" value="<?php echo esc_attr( $value ); ?>" />
        </label>
    </p>
    <?php
}, 10, 1 );
```

### tsmap_do_sitemap_{$sitemap}

Action fired to render a specific sitemap type.

#### Parameters

- `$target` (string) - Sitemap target (e.g., post type, taxonomy)

#### Example

```php
// Render custom sitemap
add_action( 'tsmap_do_sitemap_custom', function( $target ) {
    header( 'Content-Type: application/xml; charset=UTF-8' );
    echo '<?xml version="1.0" encoding="UTF-8" ?>' . "\n";
    echo '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">' . "\n";
    // Output custom sitemap content
    echo '</urlset>';
    exit;
}, 10, 1 );
