========
KeyCloak
========

Templates, init container etc to setup keycloak automagically with ENV variables.

Used as git submodule
---------------------

This repo is used as submodule in https://github.com/pvarki/docker-rasenmaeher-integration
it is probably a good idea to handle all development via it because it has docker composition
for bringin up all the other services rasenmaeher-api depends on

Login theme
-----------

The image contains the login theme ``opendefence`` in ``themes/opendefence``.
The theme extends the ``keycloak`` theme. It changes only the password form.

The password form shows the link **Continue in OpenDefence**.
The link opens the OpenDefence app with the address of the page.
The app then completes the sign-in with the certificate of the user.

The page shows the link only when its address is an authorize URL with a ``redirect_uri`` parameter.
The page does not show the link when the name of the client is ``MAS`` (any letter case).
The Matrix Authentication Service gives its own link.

To enable the theme, set ``"loginTheme": "opendefence"`` in the realm configuration.

The theme file ``login.ftl`` is a copy of the ``login.ftl`` of the Keycloak base theme.
When you change the Keycloak version, copy the new base file and add the link again.

Versioning
----------

Versioning is handled with bump-my-version_. To increment, use ``bump-my-version bump build``.

You can use ``bump-my-version show-bump`` to see how each option would affect the version.

  - Major, minor and patch are the Keycloak version
  - Build is change date for *this repo*

.. _bump-my-version: https://github.com/callowayproject/bump-my-version

pre-commit notes
----------------

Make sure pre-commit is installed::

    pre-commit install --install-hooks

And it's a good idea to run it regularly before committing::

    pre-commit run --all-files
