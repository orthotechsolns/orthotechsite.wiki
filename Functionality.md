# Queries
## 1. archive-faq.php:
```php
<?php

$query = new WP_Query(array(
    'post_type'      => 'faq',
    'posts_per_page' => -1,
    'orderby'        => 'date',
    'order'          => 'DESC'
));

if ($query->have_posts()) {
    echo '<div class="faq-list">';
    while ($query->have_posts()) {
        $query->the_post();
         '<p>' . get_the_title() . '<p>';
         '<p>' . get_the_content() . '<p>';
    }
    wp_reset_postdata();
} 
?>
```

The purpose of this query is to retrieve all the FAQ posts from a custom post type (FAQ post type) and display the FAQs starting with the newest ones first.

## 2. archive-product.php
```php
global $wp_query;
$temp_query = $wp_query; // Store the original query

// Create custom query for products
$args = array(
    'post_type'      => 'product',
    'posts_per_page' => 4,
    'paged'          => $paged,
);

$wp_query = new WP_Query($args);
?>

<div class="<?php echo esc_attr( $container_class ); ?> products-container">
    <div class="row">
        <div class="nv-index-posts col">
            <div class="products-header">
                <h1 class="page-title">Products</h1>
            </div>

            <?php
            // Display products count
            echo '<p class="products-count">Showing ' . $wp_query->found_posts . ' products</p>';
            
            if ($wp_query->have_posts()) {
                echo '<div class="products-grid">';
                
                while ($wp_query->have_posts()) {
                    $wp_query->the_post();
                    
                    // Format image path
                    $image_name = str_replace(' ', '-', get_the_title());
                    $product_image_url = site_url('/wp-content/uploads/2025/03/' . $image_name . '-300x300.jpg');
                    
                    echo '<div class="product-card">';
                    
                    // Product image
                    echo '<div class="product-image">';
                    echo '<a href="' . get_permalink() . '">';
                    echo '<img src="' . esc_url($product_image_url) . '" alt="' . get_the_title() . '" />';
                    echo '</a>';
                    echo '</div>';
                    
                    // Product details
                    echo '<div class="product-details">';
                    echo '<h2 class="product-title"><a href="' . get_permalink() . '">' . get_the_title() . '</a></h2>';
                    
                    // Product description (if available)
                    if (function_exists('get_field') && get_field('product_description')) {
                        echo '<div class="product-excerpt">' . wp_trim_words(get_field('product_description'), 15) . '</div>';
                    }
                    
                    echo '<a href="' . get_permalink() . '" class="product-link">View Details</a>';
                    echo '</div>';
                    
                    echo '</div>'; // End product-card
                }
            
            $wp_query = $temp_query;
            wp_reset_postdata();
            ?>
```
The purpose of this query is to display 4 products per page from a custom post type (Products post type.) The code ensures pagination and displays the products' image, title, and description. In the event that no products were found, it informs the user by displaying a "no products found" message. The query uses custom HTML to make the product layout look nicer and more organized.


## 3. archive-testimonials.php
```php
$query = new WP_Query(array(
                'post_type'      => 'testimonial',
                'posts_per_page' => 4,
                'orderby'        => 'date',
                'order'          => 'DESC',
                'paged'          => $paged
            ));
            
            if ($query->have_posts()) {
                echo '<div class="testimonials-container">';
                while ($query->have_posts()) {
                    $query->the_post();
                    
                    $customer_name = get_post_meta(get_the_ID(), 'customer_name', true);
                    if (empty($customer_name)) {
                        $customer_name = get_the_title();
                    }
                    
                    $customer_review = get_post_meta(get_the_ID(), 'customer_review', true);
                    if (empty($customer_review)) {
                        $customer_review = get_the_content();
                    }
                    
                    $review_date = get_field('review_date', get_the_ID());

                    if ($review_date) {
                        $review_date = date('dS M Y', strtotime($review_date));
                    } else {
                        $review_date = get_the_date('d M Y');
                    }
                    
                    $verified_purchase = get_post_meta(get_the_ID(), 'verified_purchase', true);
                
                wp_reset_postdata();
            } else {
                echo '<p>No testimonials found.</p>';
```
The purpose of this query is to display 4 products per page from a custom post type (Testimonials post type.) The code ensures pagination and displays the testimonials' customer name, review review date, verified purchase, and related products. The testimonials are sorted by most recent first. In the event that no testimonials were found, it informs the user by displaying a "no testimonials found" message. The query uses custom HTML to make the testimonials layout look nicer and more organized.


# User Roles
1. Content Manager `Full access to FAQs, Testimonials, ability to upload media`
2. Customer `Access to publish and edit their own posts on the forum`
3. Customer Service Representative (CSR) `Full access to FAQs`

# Interactive Features
## 1. AI Chatbot
We feature a floating action button on all pages which users can easily click/tap to access an AI chatbot window in which they can ask a myriad of questions about our products or orthopedic technology in general.

## 2. Search
Enables searching through the website's content for FAQs, Products, forum posts.