CL exposure to the Supply Stations on Expedition Extension's Physics Wagon

```csharp
using System;
using System.Collections.Generic;
using Photon.Pun;
using UnityEngine;

namespace CustomLogic
{
    /// <summary>
    /// Functions related to Expedition Extension.
    /// </summary>
    [CLType(Name = "Expedition", Abstract = true, Static = true)]
    partial class CustomLogicExpeditionBuiltin : BuiltinClassInstance
    {
        [CLConstructor]
        public CustomLogicExpeditionBuiltin(){}

        /// <summary>
        /// Gets a list of all EE supply stations in the scene (wagons and logisticians.)
        /// </summary>
        [CLMethod(Static = true, ReturnTypeArguments = new[] { "EESupplyStation" })]
        public CustomLogicListBuiltin GetSupplyStations()
        {
            var list = new CustomLogicListBuiltin();
            foreach (var supplyStation in GameObject.FindObjectsByType<SupplyStation>(FindObjectsSortMode.None))
            {
                list.Add(new CustomLogicEESupplyStation(supplyStation));
            }
            return list;
        }

        /// <summary>
        /// Gets a list of all EE cannons in the scene.
        /// </summary>
        [CLMethod(Static = true, ReturnTypeArguments = new[] { "EECannon" })]
        public CustomLogicListBuiltin GetCannons()
        {
            var list = new CustomLogicListBuiltin();

            foreach (var cannon in GameObject.FindObjectsByType<CannoneerCannon>(FindObjectsSortMode.None))
            {
                list.Add(new CustomLogicEECannon(cannon));
            }

            return list;
        }

        /// <summary>
        /// Toggles an expedition role for a player
        /// </summary>
        /// <param name="player">The player to set the role for</param>
        /// <param name="role">The role to set</param>
        [CLMethod(Static = true)]
        public void SetRole(CustomLogicPlayerBuiltin player, string role)
        {
            if (!PhotonNetwork.IsMasterClient) return;
            if (!Enum.TryParse(typeof(ExpeditionRole), role, out object result)) return;
            ExpeditionUiManager.Instance.GiveRole(player.Player, (ExpeditionRole)result);
        }

        /// <summary>
        /// Checks if a player has an expedition role
        /// </summary>
        /// <param name="player">The player to check</param>
        /// <param name="role">The role to check for</param>
        [CLMethod(Static = true)]
        public bool HasRole(CustomLogicPlayerBuiltin player, string role)
        {
            if (!Enum.TryParse(typeof(ExpeditionRole), role, out object result)) return false;
            return player.Player.CustomProperties.ContainsKey(ExpeditionUiManager.RoleName((ExpeditionRole)result));
        }

    }
}