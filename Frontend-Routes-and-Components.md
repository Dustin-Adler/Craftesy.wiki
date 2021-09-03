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
    * ``productIndex`` _Component_
    * ``login`` _Modal_ Etsy only has a modal on the main page that can be used to sign in.

* ``/products/${productId}``: **Route**
    * ``productIndexItem`` _Component_
    * ``productReviews`` _Component_
    * ``purchaseForm`` _Component_

* ``/cart``: **Route**
    * ``cartIndex`` : _Component_
        * ``cartIndexItem`` : _Component_
        * ``paymentInfo`` : _Component_

## Bonus
All bonus routes will be implemented as containers which would utilize the ``productIndex`` as the _Component_.
* ``/weapons``: **Route**
* ``/armor``: **Route**
* ``/alchemy``: **Route**
* ``/enchantments``: **Route**
* ``/woodworking``: **Route**
* ``/metallurgy``: **Route**