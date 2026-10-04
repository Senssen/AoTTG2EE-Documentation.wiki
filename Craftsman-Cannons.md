CL exposure to craftsman cannons
```csharp
using Photon.Pun;

namespace CustomLogic
{
    /// <summary>
    /// Represents a single EE cannon.
    /// </summary>
    [CLType(Name = "EECannon", Abstract = true)]
    partial class CustomLogicEECannon : BuiltinClassInstance
    {
        private readonly CannoneerCannon cannon;

        public CustomLogicEECannon(CannoneerCannon cannon)
        {
            this.cannon = cannon;
        }

        /// <summary>
        /// Current amount of ammunition remaining.
        /// -1 means unlimited ammunition.
        /// </summary>
        [CLProperty]
        public int Ammo
        {
            get => cannon.Ammo;
            set
            {
                if (!PhotonNetwork.IsMasterClient)
                    return;

                cannon.photonView.RPC(
                    nameof(CannoneerCannon.SetAmmoRPC),
                    RpcTarget.AllBuffered,
                    value
                );
            }
        }

        /// <summary>
        /// Maximum amount of ammunition this cannon can hold.
        /// -1 means unlimited ammunition.
        /// </summary>
        [CLProperty]
        public int MaxAmmo
        {
            get => cannon.MaxAmmo;
            set
            {
                if (!PhotonNetwork.IsMasterClient)
                    return;

                cannon.photonView.RPC(
                    nameof(CannoneerCannon.SetAmmoAmountRPC),
                    RpcTarget.AllBuffered,
                    value
                );
            }
        }

        /// <summary>
        /// Whether this cannon has unlimited ammunition.
        /// </summary>
        [CLProperty]
        public bool UnlimitedAmmo => cannon.UnlimitedAmmo;

        /// <summary>
        /// Enables or disables the line renderer on this cannon.
        /// </summary>
        [CLProperty]
        public bool LineRenderer
        {
            get => cannon.CannonLine.enabled;
            set
            {
                if (!PhotonNetwork.IsMasterClient)
                    return;

                cannon.photonView.RPC(
                    nameof(CannoneerCannon.SetLineRendererRPC),
                    RpcTarget.AllBuffered,
                    value
                );
            }
        }

        /// <summary>
        /// Enables or disables the line renderer override for this cannon.
        /// When enabled, LineRendererOverrideValue determines whether the line is visible.
        /// </summary>
        [CLProperty]
        public bool LineRendererOverride
        {
            get => cannon._lineRendererOverride;
            set
            {
                if (!PhotonNetwork.IsMasterClient)
                    return;

                cannon.photonView.RPC(
                    nameof(CannoneerCannon.SetLineRendererOverrideRPC),
                    RpcTarget.AllBuffered,
                    value
                );
            }
        }

        /// <summary>
        /// Determines whether the line renderer is visible while LineRendererOverride is enabled.
        /// </summary>
        [CLProperty]
        public bool LineRendererOverrideValue
        {
            get => cannon._lineRendererOverrideValue;
            set
            {
                if (!PhotonNetwork.IsMasterClient)
                    return;

                cannon.photonView.RPC(
                    nameof(CannoneerCannon.SetLineRendererOverrideValueRPC),
                    RpcTarget.AllBuffered,
                    value
                );
            }
        }

        /// <summary>
        /// Refills this cannon to its configured maximum ammunition.
        /// </summary>
        [CLMethod]
        public void RefreshAmmo()
        {
            if (!PhotonNetwork.IsMasterClient)
                return;

            cannon.photonView.RPC(
                nameof(CannoneerCannon.RefreshAmmoRPC),
                RpcTarget.AllBuffered
            );
        }

        /// <summary>
        /// Sets custom cannon damage.
        /// </summary>
        [CLProperty]
        public int Damage
        {
            get => cannon.CustomDamage;
            set
            {
                if (!PhotonNetwork.IsMasterClient)
                    return;

                cannon.photonView.RPC(
                    nameof(CannoneerCannon.SetCustomDamageRPC),
                    RpcTarget.AllBuffered,
                    value
                );
            }
        }

        /// <summary>
        /// Whether this cannon is currently mounted by a player.
        /// </summary>
        [CLProperty]
        public bool IsMounted => cannon.IsMounted;
    }
}