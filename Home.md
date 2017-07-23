
    DevToDev_progressionEvent(
        string locationName,
        real spentTime,                // seconds, integer
        real spentDot,
        real spentBomb,
        real spentPaint,
        real spentTurns,
        real spentMoreTurns,
        real spentOpenBoxes,
        real success,
        real difficulty,
        real playHour,
        real coinsSpentProgress,
        real coinsSpentFinal,          // this will be sended only on (success > 0.5f)
        real coinsBalance)

    DevToDev_levelUp(double level)

    DevToDev_tutorialCompleted(double tutorialStep)

    DevToDev_customEvent(String customEvent)

    DevToDev_inAppPurchase(
        String purchaseId,        // unique purchase Id (max. 32 symbols)
        String purchaseType,      // purchase type or group (max. 96 symbols)
        double purchaseAmount,    // count of purchased goods
        double purchasePrice,     // cost of purchased goods (total cost - if several goods were purchased)
        String purchaseCurrency); // currency name (max. 24 symbols)


    DevToDev_verifyPayment(
        String paymentId,             // transaction ID
        double inAppPrice,            // product price (in user's currency)
        String inAppName,             // product name
        String inAppCurrencyISOCode,  // transaction currency (ISO 4217 format)
        String receipt,
        String signature,
        String publicKey);

    DevToDev_setUserInfo(
        string gender,                // "male", else female
        string name,                  // name
        real ageRange,                // age range (one number)
        string fb-id,                 // facebook id (as string)
        string locale,                // locale
        string email,                 // email
        real moneySpent);             // moneySpent

----------------------------

    Adjust_event(string eventCode);
	
    Adjust_IAP(
        string eventCode,
        real sum,
        String currency);
	
