# Content Security Policies

## Applying to all Custom Visualizations

MooD Custom Visualizations are encapsulated within a secure iFrame, and by default are not permitted to access material outside of the current web site.

This can cause problems for components which require external sites for their core features, or simply need to reach an image.

Access to external resources are controlled by a Content Security Policy (CSP), which can now be modified, for __all__ Custom Visualizations in a central location, by Administrators via Business Architect; allowing access to the resources required. 

This impacts both Active Publisher and Web Preview, but does not affect the default CSP that MooD uses for the main page and its own controls; these can be edited through the Web.config file.

To revert the CSP to the default setting, delete the entire text in this field for it to automatically re-populate with its default value.

[[csp-configuration.png]]

Feature introduced in 16.082

## Applying to specific Custom Visualizations

The CSP can be altered for specific instances of a Custom Visualization. This is achieved by applying a MooD XHTML Action Panel with specific JavaScript to set the required 'csp' attribute on the iFrame, and by using the URLRewriter module to override the value of the Content-Security-Policy header returned by the iFrame page. Specific details of how to do this can be acquired by contacting IIG MooD support.

When crafting an alternative Content-Security-Policy, it is important to ensure that directives are extended in a specific fashion e.g. if the visualization needs to connect to 'mydomain.com' then change connect-src to "'self' mydomain.com" rather than remove the directive.
