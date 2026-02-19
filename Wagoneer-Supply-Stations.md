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
        /// The number of refills left for this supply station. -1 indicates infinite refills.
        /// </summary>
        [CLProperty]
        public int RefillsLeft
        {
            get => supplyStation.RefillsLeft;
            set => supplyStation.RefillsLeft = value;
        }
    }
}```