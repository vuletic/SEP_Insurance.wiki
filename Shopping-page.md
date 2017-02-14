Main feature of the application is shopping. Over here, customer can pick desired insurance, enter required personal data, and pay his insurance. After doing all of this, customer has bought it's insurance, and e-mail comes to it's addres as a confirmation.

![Shopping page](https://github.com/vuletic/SEP_Insurance/blob/br/Git_images/shopping.png)

Shopping process is divided into five stages. Before going to the next stage, all of the entered data [are checked](https://github.com/vuletic/SEP_Insurance/wiki/Validation). If everything is valid, next stage is shown to customer. Note that persons birth date can be extracted from it's JMBG, so we can check if person is adult (required if he is owner of some property), or which insurance category he belongs.

First stage is about main insurance options, second is about customers and sport activity (which is optional). Third and fourth page are also optional and customer can easily pick weather or not he wants to buy that option. If customer wants to by some of additional options he has to enter data required for that option.

Fifth stage is about entering insurance carrier, if anyone of insurees is adult you can add his e-mail address and mark him as an insurance carrier. If none of the insurees is adult, or for some another reason you want to make carrier an independent person, you can choose so. Person you enter won't be covered with insurance.

![Choose carrier](https://github.com/vuletic/SEP_Insurance/blob/br/Git_images/carrier.png)

When customer clicks to finish process, application will collect data, calculate insurance price and point customer to the [preview page](https://github.com/vuletic/SEP_Insurance/wiki/Preview-page).
