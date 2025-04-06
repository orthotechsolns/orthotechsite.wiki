## Queries
1. archive-faq.php:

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

The purpose of this query is to retrieve all the FAQ posts from a custom post type (FAQ post type) and display the FAQs starting with the newest ones first.



2. archive-product.php

// Override global $wp_query with our custom query for proper pagination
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
                
                echo '</div>'; // End products-grid
            
                echo '<div class="products-pagination"><div class="custom-pagination">';
                
                echo paginate_links(array(
                    'prev_text' => '&laquo; Previous',
                    'next_text' => 'Next &raquo;',
                    'type' => 'list',
                ));
                
                echo '</div></div>';
                
            } else {
                echo '<div class="no-products"><p>No products found.</p></div>';
            }
            
            $wp_query = $temp_query;
            wp_reset_postdata();
            ?>

The purpose of this query is to display 4 products per page from a custom post type (Products post type.) The code ensures pagination and displays the products' image, title, and description. In the event that no products were found, it informs the user by displaying a "no products found" message. The query uses custom HTML to make the product layout look nicer and more organized.



3. archive-testimonials.php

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
                    
                    // Display testimonial card
                    echo '<div class="testimonial-card">';
                    echo '<h3 class="customer-name">' . esc_html($customer_name) . '</h3>';
                    
                    // Display verified purchase status if true
                    if ($verified_purchase === 'Yes' || $verified_purchase === '1' || $verified_purchase === 1 || $verified_purchase === true) {
                        echo '<span class="verified-badge"><span class="dashicons dashicons-yes"></span> Verified Purchase</span>';
                    }
                    
                    echo '<div class="review-content">' . wpautop(wp_kses_post($customer_review)) . '</div>';
                    echo '<div class="review-date">' . esc_html($review_date) . '</div>';
                    
                    // Display related products if available
                    $related_products = get_field('related_products', get_the_ID());
                    if ($related_products && !empty($related_products)) {
                        echo '<div class="testimonial-related-products">';
                        echo '<h6>Related Products</h6>';
                        echo '<div class="related-products-grid">';
                        
                        foreach ($related_products as $product) {
                            echo '<div class="related-product-card">';
                            echo '<a href="' . get_permalink($product->ID) . '">';
                            
                            if (has_post_thumbnail($product->ID)) {
                                echo '<div class="related-product-image">';
                                echo get_the_post_thumbnail($product->ID, 'thumbnail');
                                echo '</div>';
                            }
                            
                            echo '<h5>' . get_the_title($product->ID) . '</h5>';
                            echo '</a>';
                            echo '</div>';
                        }
                        
                        echo '</div>'; // End related-products-grid
                        echo '</div>'; // End testimonial-related-products
                    }
                    
                    echo '</div>'; // End testimonial-card
                }
                echo '</div>'; // End testimonials-container
                
                // Add pagination
                $pagination = paginate_links(array(
                    'base'         => str_replace(999999999, '%#%', esc_url(get_pagenum_link(999999999))),
                    'total'        => $query->max_num_pages,
                    'current'      => max(1, $paged),
                    'format'       => '?paged=%#%',
                    'show_all'     => false,
                    'type'         => 'plain',
                    'end_size'     => 2,
                    'mid_size'     => 1,
                    'prev_next'    => true,
                    'prev_text'    => '&laquo; Previous',
                    'next_text'    => 'Next &raquo;',
                    'add_args'     => false,
                    'add_fragment' => '',
                ));
                
                if ($pagination) {
                    echo '<div class="testimonials-pagination">';
                    echo $pagination;
                    echo '</div>';
                }
                
                wp_reset_postdata();
            } else {
                echo '<p>No testimonials found.</p>';
                
The purpose of this query is to display 4 products per page from a custom post type (Testimonials post type.) The code ensures pagination and displays the testimonials' customer name, review review date, verified purchase, and related products. The testimonials are sorted by most recent first. In the event that no testimonials were found, it informs the user by displaying a "no testimonials found" message. The query uses custom HTML to make the testimonials layout look nicer and more organized.

## User Roles
1. Content Manager
2. Customer
3. Customer Service Representative (CSR)

## Interactive Features
1. AI Chatbot
We feature a floating action button on all pages which users can easily click/tap to access an AI chatbot window in which they can ask myriad questions about our products or orthopedic technology in general.

## Search