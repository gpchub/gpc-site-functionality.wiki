Container is an object that makes settings pages or custom fields for a post type or a taxonomy.

    use GpcSiteFunctionality\Lib\Gpc_Fields\Field_Container;
    use GpcSiteFunctionality\Lib\Gpc_Fields\Field_Factory;

    ...

    $container = Field_Container::instance();
    $container->make('settings', 'my-settings', 'My Settings')
        ->add_fields( [
            Field_Factory::make('text', 'text-field', 'Text field')
        ] );

## Common container methods

### make

Create a container.

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| $type     | string | Container type. Support `'settings'`, `'post_meta'`, `'term_meta'`  |
| $id       | string | Container id. Will be used as `option_name` for settings page or as metabox id for post type.    |
| $title    | string | Container id. Will be used as menu title and page title for settings page or as metabox title |

### add_fields

Add fields to this container.

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| $fields     | array | Array of fields in this container  |

## Settings page methods

### set_capability

Set the capability, such as 'manage_options'.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $capability | string | User capability |

### set_menu_icon

Set icon (dashicon) for setting page menu in admin.

| Parameter | Type   | Description                       |
| --------- | ------ | --------------------------------- |
| $icon     | string | The [dashicon icon](https://developer.wordpress.org/resource/dashicons/) for the menu, such as `'dashicons-admin-site'` |

### set_menu_position

Set the order of this page menu in the WordPress admin menu.

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| $position     | int | Menu position  |

WordPress menu order:

- 2 – Dashboard
- 4 – Separator
- 5 – Posts
- 10 – Media
- 15 – Links
- 20 – Pages
- 25 – Comments
- 59 – Separator
- 60 – Appearance
- 65 – Plugins
- 70 – Users
- 75 – Tools
- 80 – Settings
- 99 – Separator

### set_menu_parent

Set the location of this page in dashboard menu, such as in menu `Settings`, `Appearance`, `Tools`, `Plugins` or another custom menu. If not set menu parent, this page menu will be appear as a top-level menu.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $parent | string | Parent menu id |

Supported WordPress menu:
- `'themes'` - Appearance
- `'plugins'` - Plugins
- `'tools'` - Tools
- `'options'` - Settings

### set_page_description
Set HTML content in top of this setting page.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $description | string | Page description, allow HTML |

## Post meta methods

### where

Set post type in which this metabox will be displayed.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $post_type | string \| array | Post type(s) has this meta box |

### set_context

Set metabox location.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $context | string | Meta box location. Accepts `'normal'`, `'side'`, and `'advanced'`. Default `'advanced'`. |

### set_priority

Set metabox priority.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $priority | string | Meta box priority. Accepts `'high'`, `'core'`, `'default'`, or `'low'`. Default `'default'`. |

## Term meta methods

### where

Set taxonomy in which this container will be displayed.

| Parameter   | Type   | Description   |
| ----------- | ------ | ------------- |
| $taxonomy | string \| array | Taxonomy or list of taxonomies have this container |


