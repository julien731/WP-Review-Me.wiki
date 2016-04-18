This wiki contains the documentation for WP Review Me. While the library is extremely simple to use, it has a few advanced options that need clarification. Also, this doc will detail how the various integrations work.

## Creating a Review Action

In its simplest form, the library only requires 2 parameters: the product type (`plugin` or `theme`) and the product slug.

The product slug *must* be exactly the same as is on WordPress.org.

### Example

In this example, I will create a review action for one of my plugins called [Awesome Support](https://wordpress.org/plugins/awesome-support/).

The plugin slug on WordPress.org is `awesome-support`, so this is how I will instantiate the class:

```
new WRM_WordPress( array( 'type' => 'plugin', 'slug' => 'awesome-support' ) );
```

That's it. In 10 days (default value) after installation, the plugin will ask the user to leave a review.

![WP Review Me](http://i.imgur.com/c8vMZDn.png)

## Integrations

- [WordPress](https://github.com/julien731/WP-Review-Me/wiki/Integration:-WordPress)
- [Easy Digital Downloads](https://github.com/julien731/WP-Review-Me/wiki/Integration:-EDD)