CL exposure to the Supply Stations on Expedition Extension's Physics Wagon

```csharp
using System;

namespace CustomLogic
{
    /// <summary>
    /// Represents a single EE supply station.
    /// </summary>
    [CLType(Name = "EESupplyStation", Abstract = true)]
    partial class CustomLogicEESupplyStation : BuiltinClassInstance
    {
        private readonly SupplyStation supplyStation;

        public CustomLogicEESupplyStation(SupplyStation supplyStation)
        {
            this.supplyStation = supplyStation;
        }

        /// <summary>
        /// The type of the supply station, either "Wagon" or "Solo".
        /// </summary>
        [CLProperty(Enum = new Type[] { typeof(CustomLogicEESupplyStationTypeEnum) })]
        public string Type => supplyStation.SupplyStationType.ToString();

        /// <summary>
        /// Reading this returns the number of refills currently left (-1 means infinite). Setting
        /// it configures the station's max refills and resets the current count to that value.
        /// Setting this and SharedRefills separately, back-to-back, isn't atomic -- use
        /// SetRefillConfig instead if you need to change both at once.
        /// </summary>
        [CLProperty]
        public int RefillsLeft
        {
            get => supplyStation.RefillsLeft;
            set => supplyStation.SetRefillConfig(value, supplyStation.SharedRefills);
        }

        /// <summary>
        /// Whether RefillsLeft is a single count shared by every player using this station, or
        /// tracked separately per player. Defaults to the host's "Shared Wagon Refills" setting,
        /// but can be overridden per-station here. See RefillsLeft's note on setting both at once.
        /// </summary>
        [CLProperty]
        public bool SharedRefills
        {
            get => supplyStation.SharedRefills;
            set => supplyStation.SetRefillConfig(supplyStation.MaxRefills, value);
        }

        /// <summary>
        /// Sets the station's max refills and shared/per-player mode together in one call. Prefer
        /// this over setting RefillsLeft and SharedRefills separately when changing both.
        /// </summary>
        [CLMethod]
        public void SetRefillConfig(int maxRefills, bool shared)
        {
            supplyStation.SetRefillConfig(maxRefills, shared);
        }
    }
}
```
```csharp
namespace CustomLogic
{
    [CLType(Name = "EESupplyStationTypeEnum", Static = true, Abstract = true)]
    partial class CustomLogicEESupplyStationTypeEnum : BuiltinClassInstance
    {
        [CLConstructor]
        public CustomLogicEESupplyStationTypeEnum() { }

        private static readonly string SoloValue = SupplyStationType.Solo.ToString();
        private static readonly string WagonValue = SupplyStationType.Wagon.ToString();

        [CLProperty]
        public string Solo => SoloValue;

        [CLProperty]
        public string Wagon => WagonValue;
    }
}