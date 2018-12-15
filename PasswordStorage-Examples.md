            const string testPassword = "9ddxXgoXCPpvr4Vi";
            var hashedPassword = PasswordStorage.CreateHash(testPassword);


            const string testPassword = "Y6uwns7ipyi3Xdfs";
            var hashedPassword = PasswordStorage.CreateHash(testPassword);

            var passwordIsCorrect = PasswordStorage.VerifyPassword(testPassword, hashedPassword);
