## Example for adding taxonomy custom fields.

    use GpcSiteFunctionality\Lib\Gpc_Fields\Field_Container;
    use GpcSiteFunctionality\Lib\Gpc_Fields\Field_Factory;

    ...

    $container->make('term_meta', 'project_cat_info', 'Project category info')
        ->where('project_cat')
        ->add_fields( [
            Field_Factory::make('text', 'project-custom-name', 'Project Custom Name'),
            Field_Factory::make('textarea', 'project-description', 'Project Description'),
            Field_Factory::make('checkbox', 'project-checkbox', 'Project checkbox'),
            Field_Factory::make('checkbox', 'project-checkbox-list', 'Project checkbox list')
                ->set_multiple(true)
                ->set_options([
                    'option-1' => 'Option 1',
                    'option-2' => 'Option 2',
                    'option-3' => 'Option 3',
                    'option-4' => 'Option 4',
                ]),
            Field_Factory::make('radio', 'project-radio-list', 'Project radio list')
                ->set_options([
                    'option-1' => 'Option 1',
                    'option-2' => 'Option 2',
                    'option-3' => 'Option 3',
                    'option-4' => 'Option 4',
                ]),
            Field_Factory::make('select', 'project-select', 'Project select')
                ->set_options([
                    'option-1' => 'Option 1',
                    'option-2' => 'Option 2',
                    'option-3' => 'Option 3',
                    'option-4' => 'Option 4',
                ]),
            Field_Factory::make('number', 'project-number', 'Project Number')
                ->set_min(0)
                ->set_max(10),
            Field_Factory::make('colorpicker', 'project-color', 'Project color'),
            Field_Factory::make('datepicker', 'project-date', 'Project date'),
            Field_Factory::make('media', 'project-image', 'Project image'),
            Field_Factory::make('gallery', 'project-gallery', 'Project gallery'),
            Field_Factory::make('select-post', 'project-posts', 'Project posts')
                ->set_post_type('gpc_project'),
            Field_Factory::make('select-term', 'project-terms', 'Project terms')
                ->set_taxonomy('category'),
        ] );

## Get term meta values

    $project_name = get_term_meta( $term_id, 'project-custom-name', true );
