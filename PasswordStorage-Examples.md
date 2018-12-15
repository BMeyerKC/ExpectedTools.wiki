     using ExpectedTools;
     
     public void AccountAddPassword(string password)
     {
          var hashedPassword = PasswordStorage.CreateHash(password);
           //Store hashedPassword in database next to AccountId
      }
      
      public bool AccountPasswordVerify(int accountId, string testPassword)
      {
           //get stored hashedPassword from database
           return PasswordStorage.VerifyPassword(testPassword, hashedPassword);
      }
