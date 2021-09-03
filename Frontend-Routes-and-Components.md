## Crafetsy 
# Components will use the following layout
* ``Root``
    * ``App``
        * ``NavLinks`` includes search bar, cart, and profile
        * ``Main all`` products
        * ``Footer`` info links

# Frontend routing is laid out as below

* ``/``: **Route**
    * ``navLinks`` _Component_
    * ``footer`` _Component_
    * ``splash`` _Component_
    * ``login`` _Modal_ Etsy only has a modal on the main page that can be used to sign in.

* ``/cart``: **Route**
    * ``cart-items`` : _Component_

* ``/${category}/:id/details`` **Route**
    * ``productDetails`` : _Component_
    * ``productReviews`` : _Component_

* ``/weapons``: **Route**
    * ``swordsProduct`` : _Component_

* ``/armor``: **Route**
    * ``armorProduct`` : _Component_

* ``/alchemy``: **Route**
    * ``alchemyProduct`` : _Component_

* ``/enchantments``: **Route**
    * ``enchantmentsProduct`` : _Component_

* ``/woodworking``: **Route**
    * ``woodworkingProduct`` : _Component_

* ``/metallurgy``: **Route**
    * ``metallurgyProduct`` : _Component_

* ``/deals``: **Route**
    * ``dealsProduct`` : _Component_

* ``/deals``: **Route**
    * ``dealsProduct`` : _Component_