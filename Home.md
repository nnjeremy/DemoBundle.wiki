Welcome to the DemoBundle wiki!

how to install

Download Composer:

`php -r "readfile('https://getcomposer.org/installer');" | php`

Install Symfony2:

`php composer.phar create-project symfony/framework-standard-edition Symfony/`

Update Symfony Composer:

`[...]
    "require" : {
        [...]
        "company/demobundle" : "dev-master"
    },

    "repositories" : [{

        "type" : "vcs",

        "url" : "https://github.com/nnjeremy/DemoBundle.git"

    }],

    [...]`

Update Symfony:

`php composer.phar update company/demobundle`

update app/AppKernel:

`new Company\DemoBundle\CompanyDemoBundle(),`

update root:

`company_demo_bundle:

    resource: "@CompanyDemoBundle/Resources/config/routing.yml"

    prefix:   /`

test:

`php app/console server:start`

`http://127.0.0.1:8000/hello/azerty`