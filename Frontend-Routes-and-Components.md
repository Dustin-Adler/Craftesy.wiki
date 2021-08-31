## Crafetsy 
# Components will use the following layout
* ``Root``
    * ``App``
        * ``NavLinks`` includes search bar, cart, and profile
        * ``Main all`` products
        * ``Footer`` info links

# Frontend routing is laid out as below

* ``/``: **Route**
    * ``nav links`` _Component_
    * ``footer`` _Component_
    * ``splash`` _Component_
    * ``login`` _Modal_ Etsy only has a modal on the main page that can be used to sign in.

* ``/cart``: **Route**
    * ``cart-items`` : _Component_

* ``/${category}/:id/details`` **Route**
    * ``product-details`` : _Component_
    * ``product-reviews`` : _Component_

* ``/weapons``: **Route**
    * ``swords-product`` : _Component_

* ``/armor``: **Route**
    * ``armor-product`` : _Component_

* ``/alchemy``: **Route**
    * ``alchemy-product`` : _Component_

* ``/enchantments``: **Route**
    * ``enchantments-product`` : _Component_

* ``/woodworking``: **Route**
    * ``woodworking-product`` : _Component_

* ``/metallurgy``: **Route**
    * ``metallurgy-product`` : _Component_

* ``/deals``: **Route**
    * ``deals-product`` : _Component_

* ``/deals``: **Route**
    * ``deals-product`` : _Component_