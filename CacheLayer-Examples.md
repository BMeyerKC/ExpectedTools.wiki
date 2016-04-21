`        public User UserByUserId(string userId)
        {
            return CacheLayer.Get("User_" + userId, () =>
            {
                var sql = @"
                    select u.*
                    from Users u
                    where u.UserId = @userId
                ";

                return new dbConnection().Single<User>(sql, new { userId });

            }, Utils.CacheExpirationType.Absolute, new TimeSpan(0, 1, 0));
        }
`