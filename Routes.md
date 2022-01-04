# Creating Routes

All new apps start out with a default get route, e.g. "/<app_name>'. Routes can be added, removed, and disabled at any time. Below is an example of a basic get route and a post route for an app named "default".
```
# Required Imports
from NAPyF.App import App
from NAPyF.Types import Route, Method

# Imports the function that runs on the default_post route
from Apps.default.RequestFunctions import default_post

# Define the app and add routes, included parameters are required for all apps
def default(global_static_directory, base_directory):

    # Initalize app with name 'default'
    app = App('default')

    # Add context to default route. Title required for the default template.
    app.default_route.context = {'title': 'Default', 'app_name': app.name}

    # Define locations of HTML templates for the '/default' route
    app.default_route.html_templates = {
        'head': f'{global_static_directory}/templates/head.html',
        'content': f'{app.template_directory}/index.html',
        'foot': f'{global_static_directory}/templates/foot.html'
    }

    # Add default route to active_routes.py so that it is accessible
    app.add_route(app.default_route)

    # Initialize a custom get route, in this case the root route for the whole server
    default_get_route = Route(

        # This parameter is required
        app_name=app.name,

        # Access path that points to this route
        route_path='/',

        # The document that will be served
        file_path=f'{app.template_directory}/index.html',

        # Context for this route, title is required for default template
        context={'title': 'Default', 'app_name': app.name},

        # The request method for this route
        request_method=Method.GET.value,

        # Authorization level required to access route, 0 is anybody authenticated or not can access this route.
        auth_level_required=0
    )

    # Add HTML templates to the '/' route
    default_get_route.html_templates = {
        'head': f'{global_static_directory}/templates/head.html',
        'content': f'{app.template_directory}/index.html',
        'foot': f'{global_static_directory}/templates/foot.html'
    }

    # Add route to active_routes.py
    app.add_route(default_get_route)

    # Create a post route at '/'
    default_post_route = Route(
        app_name=app.name,
        route_path='/',
        file_path=f'{app.template_directory}/index.html',
        context={'title': 'Default', 'app_name': app.name},
        
        # Set request_method to POST
        request_method=Method.POST.value,
        auth_level_required=0
    )
    default_post_route.html_templates = {
        'head': f'{global_static_directory}/templates/head.html',
        'content': f'{app.template_directory}/index.html',
        'foot': f'{global_static_directory}/templates/foot.html'
    }

    # Define the name of the function that is called when this route is active.
    default_post_route.request_function = default_post.__name__
    app.add_route(default_post_route)
    
    # app must be returned to caller
    return app
```