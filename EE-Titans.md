Exposure to some EE Titan settings
```csharp
/// <summary>
        /// Sets the titan's regeneration percentage. Setting this changes the regen percentage for all clients.
        /// </summary>

        [CLProperty]
        public float RegenPercentage
        {
            get => Titan.titanRegenPercentage;
            set => Titan.SetRegen(value);
        }

        /// <summary>
        /// Whether the titan has the speedy modifier. Setting this changes the speedy state for all clients.
        /// </summary>

        [CLProperty]
        public bool IsSpeedy
        {
            get => Titan.IsSpeedy;
            set => Titan.SetSpeedy(value);
        }

        /// <summary>
        /// Whether the titan has the stalker modifier. Setting this changes the stalker state for all clients.
        /// </summary>
        [CLProperty]
        public bool IsStalker
        {
            get => Titan.isStalker;
            set => Titan.SetStalker(value);
        }

        /// <summary>
        /// Whether the titan has the faker modifier. Setting this changes the faker state for all clients. Can not be put on crawlers.
        /// </summary>
        [CLProperty]
        public bool IsFaker
        {
            get => Titan.isFaker;
            set => Titan.SetFaker(value);
        }

        /// <summary>
        /// Whether the titan has the warded modifier. Setting this changes the warded state for all clients. Can not be stacked ontop of hardened. Can not be put on crawlers.
        /// </summary>
        [CLProperty]
        public bool IsWarded
        {
            get => Titan.isWarded;
            set => Titan.SetWarded(value);
        }

        /// <summary>
        /// Whether the titan has the hardened modifier. Setting this changes the hardened state for all clients. Can not be stacked ontop of warded.
        /// </summary>
        [CLProperty]
        public bool IsHardened
        {
            get => Titan.isHardened;
            set => Titan.SetHardened(value);
        }

        /// <summary>
        /// Whether the titan's nape is currently hardened. If the titan does not have a wardened or hardened modifier, this makes titans immune to all damage.
        /// If set to false on a warded titan, it will act as if the titan got hit on its designated weak spot before regenerating the nape in 15 seconds. Set it back to true to skip regeneration. 
        /// if set to false on a hardened titan, thunderspears will no longer be required to kill the titan.
        /// </summary>
        [CLProperty]
        public bool HardenedNape
        {
            get => Titan.hardenedNape.activeSelf;
            set => Titan.SetHardenedNape(value);
        }
/// <summary>
        /// Sets the titan's intelligence. Titans with intelligence enabled with try to predict approach trajectories and try to intercept them.
        /// </summary>

        [CLProperty]
        public bool Intelligent
        {
            get => Titan.isIntelligent;
            set => Titan.SetIntelligent(value);
        }

        /// <summary>
        /// Sets the titan's grab eat speed. 0 is slow, 1 is normal, 2 is fast. Setting this changes the grab eat speed for all clients.
        /// </summary>

        [CLProperty]
        public int EatSpeed
        {
            get => Titan.GrabEatSpeed;
            set => Titan.SetGrabEatSpeed(value);
        }
