## Create a new field
    use GpcSiteFunctionality\Lib\Gpc_Fields\Field_Factory;
    ...
    Field_Factory::make($type, $id, $label);

| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| $type     | string | Field type  |
| $id       | string | Field id    |
| $label    | string | Field label |

### Example
Create an input text field:

    Field_Factory::make('text', 'project-custom-name', 'Project Custom Name');

## Common field methods
| Method                 | Description           |
| ---------------------- | --------------------- |
| set_placeholder($text) | Add field placeholder |
| set_description($text) | Add field description |

### Example

    Field_Factory::make('text', 'project-custom-name', 'Project Custom Name')
        ->set_description('This is field description');

## Field types
### Text
    Field_Factory::make('text', 'project-custom-name', 'Project Custom Name')

Display a HTML input element, with type in 'text', 'email', 'url', 'password'.

#### Methods
| Method                 | Description           |
| ---------------------- | --------------------- |
| set_subtype($subtype) | Set 'type' attribute for input. Support `text`, `email`, `url`, `password` |

### Number
    Field_Factory::make('number', 'project-number', 'Project Number')

Display an input type `number`

#### Methods
| Method        | Description         |
| ------------- | ------------------- |
| set_min($min) | Set `min` attribute |
| set_max($max) | Set `max` attribute |

### Textarea
    Field_Factory::make('textarea', 'project-description', 'Project Description')

Display a textarea.

#### Methods
| Method        | Description         |
| ------------- | ------------------- |
| set_rows($rows) | Set number of rows of textarea |

### Checkbox
Single checkbox:

    Field_Factory::make('checkbox', 'project-checkbox', 'Project checkbox')

Checkbox list:

    Field_Factory::make('checkbox', 'project-checkbox-list', 'Project checkbox list')
        ->set_multiple(true)
        ->set_options([
            'option-1' => 'Option 1',
            'option-2' => 'Option 2',
            'option-3' => 'Option 3',
            'option-4' => 'Option 4',
        ])

Display a checkbox or a list of checkboxes. The value is stored in database as `string` with value `'yes'` if checked or as `array` containing the checked options.

#### Methods
| Method                           | Description                          |
| -------------------------------- | ------------------------------------ |
| set_multiple(bool $value)        | Display as a checkbox list if `true` |
| set_options(array $options = []) | Set options in the list |

### Radio

    Field_Factory::make('radio', 'project-radio-list', 'Project radio list')
        ->set_options([
            'option-1' => 'Option 1',
            'option-2' => 'Option 2',
            'option-3' => 'Option 3',
            'option-4' => 'Option 4',
        ])

Display a set of radio buttons.

#### Methods
| Method                           | Description                          |
| -------------------------------- | ------------------------------------ |
| set_options(array $options = []) | Set options in the list |

### Select

    Field_Factory::make('select', 'project-select', 'Project select')
        ->set_options([
            'option-1' => 'Option 1',
            'option-2' => 'Option 2',
            'option-3' => 'Option 3',
            'option-4' => 'Option 4',
        ])

Display a dropdown field.

#### Methods
| Method                           | Description                          |
| -------------------------------- | ------------------------------------ |
| set_options(array $options = []) | Set options in the list |

### Color picker

    Field_Factory::make('colorpicker', 'project-color', 'Project color')

Display a color picker field.

### Date picker

    Field_Factory::make('datepicker', 'project-date', 'Project date')

Display a jQuery UI date picker field. The value is stored in database in `Y/m/d` format and is displayed in `d/m/Y` format.

### Media

    Field_Factory::make('media', 'project-image', 'Project image')

Display a field that allows user to select an image in WordPress media library or upload a new image. Selected image `id` will be stored in database.

### Gallery

    Field_Factory::make('gallery', 'project-gallery', 'Project gallery')

Display a field that allows user to select multiple images in WordPress media library. Selected images will be stored as an `array` of `ids`.

### Select post

    Field_Factory::make('select-post', 'project-posts', 'Project Posts')
        ->set_post_type('post-type')

Display a field that allows user to select one or multiple posts of a post type (default is `'post'`). Selected posts will be sortable. The data for this field is stored as an `array` of selected posts.

#### Methods
| Method                           | Description                          |
| -------------------------------- | ------------------------------------ |
| set_post_type( $type ) | Set post type of the list |

### Select term

    Field_Factory::make('select-term', 'project-terms', 'Project terms')
        ->set_taxonomy('taxonomy')

Display a field that allows user to select one or multiple terms of a taxonomy (default is `'category'`). Selected terms will be sortable. The data for this field is stored as an `array` of selected terms.

#### Methods
| Method                           | Description                          |
| -------------------------------- | ------------------------------------ |
| set_taxonomy( $type ) | Set taxonomy of the list |