Exposure to some EE Human settings
```csharp
        /// <summary>
        /// Whether the human can use flares.
        /// </summary>
        [CLProperty]
        public bool FlaresEnabled
        {
            get => Human.FlaresEnabled;
            set => Human.SetFlareSetting(
                "", "GlobalEnabled", value ? 1f : 0f);
        }

        /// <summary>
        /// Enables or disables a specific flare.
        /// </summary>
        [CLMethod]
        public void SetFlareEnabled(string color, bool enabled)
        {
            Human.SetFlareSetting(
                color, "Enabled", enabled ? 1f : 0f);
        }
        /// <summary>
        /// Returns whether a specific flare is enabled.
        ///</summary>
        [CLMethod]
        public bool GetFlareEnabled(string color)
        {
            var flare = Human.GetFlare(color);
            return flare != null && flare.Enabled;
        }

        /// <summary>
        /// Sets the cooldown duration of a specific flare.
        /// </summary>
        [CLMethod]
        public void SetFlareCooldown(string color, float seconds)
        {
            Human.SetFlareSetting(color, "Cooldown", seconds);
        }


        /// <summary>
        /// Sets the remaining cooldown of a specific flare.
        /// </summary>
        [CLMethod]
        public void SetFlareCooldownLeft(string color, float seconds)
        {
            Human.SetFlareSetting(color, "CooldownLeft", seconds);
        }

        /// <summary>
        /// Returns the remaining cooldown of a specific flare.
        /// </summary>
        [CLMethod]
        public float GetFlareCooldownLeft(string color)
        {
            return Human.GetFlare(color)?.GetCooldownLeft() ?? 0f;
        }

        /// <summary>
        /// Returns the cooldown duration of a specific flare.
        /// </summary>
        [CLMethod]
        public float GetFlareCooldown(string color)
        {
            return Human.GetFlare(color)?.Cooldown ?? 0f;
        }

        /// <summary>
        /// Allow to change the vertical burst cooldown.
        /// </summary>
        [CLProperty]
        public float VerticalBurstCooldown
        {
            get => Human.verticalBurstCooldownDuration;
            set => Human.verticalBurstCooldownDuration = value;
        }

        /// <summary>
        /// Allow to change the vertical burst strength.
        /// </summary>
        [CLProperty]
        public float VerticalBurstStrength
        {
            get => Human.verticalBurstStrength;
            set => Human.verticalBurstStrength = value;
        }

        /// <summary>
        /// Humans current first special.
        /// </summary>
        [CLProperty(Enum = new Type[] { typeof(CustomLogicSpecialEnum) })]
        public string FirstSpecial
        {
            get => Human.SpecialNames[0] ?? HumanSpecial.None;
            set => SetSpecial(value);
        }

        /// <summary>
        /// Humans current second special.
        /// </summary>
        [CLProperty(Enum = new Type[] { typeof(CustomLogicSpecialEnum) })]
        public string SecondSpecial
        {
            get => Human.SpecialNames[1] ?? HumanSpecial.None;
            set => SetSecondSpecial(value);
        }

        /// <summary>
        /// Humans current third special.
        /// </summary>
        [CLProperty(Enum = new Type[] { typeof(CustomLogicSpecialEnum) })]
        public string ThirdSpecial
        {
            get => Human.SpecialNames[2] ?? HumanSpecial.None;
            set => SetThirdSpecial(value);
        }
        
        
```