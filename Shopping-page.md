The main feature of the application is shopping. Over here, the customer can select his desired insurance, enter required personal data, and pay for his insurance. After doing all of this, the customer will have bought his insurance, and a confirmation e-mail will have been sent to his address.

![Shopping page](https://github.com/vuletic/SEP_Insurance/blob/br/Git_images/shopping.png)

The shopping process is divided into five stages. Before going to the next stage, all of the entered data [is checked](https://github.com/vuletic/SEP_Insurance/wiki/Validation). If everything is valid, the next stage is presented to the customer. Note that the person's birth date can be extracted from his JMBG, so we can check if the person is an adult (required if he is owner of some property), or which insurance category he belongs.

The first stage is about main insurance options, second is about customers and sport activities (which is optional). Third and fourth page are also optional and customer can easily pick whether or not he wants additional insurance options. If the customer wants to add additional insurance options, he has to enter data required for it.

The fifth stage is about selecting the insurance carrier, if anyone of the insured people is an adult, you can add his e-mail address and mark him as the insurance carrier. If none of them is an adult, or for some other reason you want to make the carrier an independent person, you can choose so. The person you enter won't be covered with insurance.

![Choose carrier](https://github.com/vuletic/SEP_Insurance/blob/br/Git_images/carrier.png)

When the customer clicks to finish the process, the application will collect data, calculate the insurance price and take the customer to the [preview page](https://github.com/vuletic/SEP_Insurance/wiki/Preview-page).
