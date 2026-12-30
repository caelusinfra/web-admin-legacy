<script lang="ts">
    import client from "../../lib/request";
    import Confirm from "../modal/Confirm.svelte";

    export let userId: string;
    let permissionToAdd: string;
    let permissions = [];
    let permissionsAvailable = [];

    // modal state
    let askForConf = false;
    let confCb: (didClickYes: boolean) => void;
    let confTitle = "";
    let confMsg = "";

    client.get('/staff/permissions?userId=' + userId).then(d => {
        permissions = d.data;
    });

    client.get('/staff/permissions/list').then(d => {
        permissionsAvailable = d.data;
    });

    const quickConfig = (arr: string[]) => {
        let promises = [];
        for (const perm of arr) {
            if (permissions.find(a => a.permission === perm)) continue;
            promises.push(client.request({
                method: 'POST',
                url: '/staff/permissions/?userId=' + userId + "&permission=" + perm,
            }));
        }
        Promise.all(promises).then(() => {
            let newPermissions = [...permissions];
            for (const item of arr) {
                if (!newPermissions.find(p => p.permission === item)) {
                    newPermissions.push({
                        permission: item,
                        userId: parseInt(userId, 10),
                    });
                }
            }
            permissions = newPermissions;
        }).catch(e => {
            alert(e.message);
        })
    }

    async function rmAll() {
        const current = [...permissions];
        if (current.length === 0) return;

        try {
            await Promise.all(current.map(p => client.request({
                method: 'DELETE',
                url: '/staff/permissions?userId=' + userId + '&permission=' + p.permission,
            })));
            permissions = [];
        } catch (e) {
            alert(e.message);
        }
    }

    function openConf(title: string, message: string, onYes: () => Promise<void> | void) {
        confTitle = title;
        confMsg = message;
        confCb = async (yes: boolean) => {
            askForConf = false;
            if (!yes) return;
            await onYes();
        };
        askForConf = true;
    }

    function askRma() {
        openConf(
            "Remove all permissions?",
            "This will remove all permissions from this user.",
            rmAll
        );
    }

    function confQuickConfig(presetName: string, preset: string[]) {
        const missing = preset.filter(perm => !permissions.find(p => p.permission === perm));
        if (missing.length === 0) {
            openConf(
                `Apply ${presetName}?`,
                "All permissions in this preset are already assigned.",
                () => Promise.resolve()
            );
            return askForConf = true;
        }
        openConf(
            `Apply ${presetName}?`,
            `This will add ${missing.length} permission(s) to this user.`,
            () => quickConfig(preset)
        );
    }
</script>

<div class="row mt-4">
    <div class="col-12">
        <h3>Permissions</h3>
        <table class="table">
            <thead>
                <tr>
                    <th>Permission</th>
                    <th>Action</th>
                </tr>
            </thead>
            <tbody>
                {#each permissions as permission}
                    <tr>
                        <td>
                            <p class="mb-0 mt-2">{permission.permission}</p>
                        </td>
                        <td>
                            <button class="btn btn-danger" on:click={() => {
                                client.request({
                                    method: 'DELETE',
                                    url: '/staff/permissions?userId=' + userId + '&permission=' + permission.permission,
                                }).then(() => {
                                    permissions = permissions.filter(v => v.permission !== permission.permission);
                                }).catch(e => {
                                    alert(e.message);
                                })
                            }}>Remove</button>
                        </td>
                    </tr>
                {/each}
            </tbody>
        </table>
    </div>

    <div class="col-4">
        <h3>Add Permission</h3>
        <select class="form-control" bind:value={permissionToAdd}>
            {#each permissionsAvailable as permission}
                <option value={permission}>{permission}</option>
            {/each}
        </select>
    </div>

    <div class="col-2 d-flex align-items-start">
        <button class="btn btn-dark mt-4" on:click={() => {
            if (permissions.find(a => a.permission === permissionToAdd)) return;
            client.request({
                method: 'POST',
                url: '/staff/permissions/?userId=' + userId + "&permission=" + permissionToAdd,
            }).then(() => {
                permissions = [...permissions, {
                    permission: permissionToAdd,
                    userId: parseInt(userId, 10),
                }];
            }).catch(e => {
                alert(e.message);
            })
        }}>Add Permission</button>

        <button class="btn btn-danger mt-4 ml-2" on:click={askRma}>Remove All</button>
    </div>

    <div class="col-12 mt-4">
        <h3>Permission Presets</h3>
        <div class="mt-4">
            <button class="btn btn-dark ml-2" on:click={() => {
                const preset = ['SetGroupIconModerationStatus', 'GetPendingGroupIcons', 'GetAssetModerationDetails', 'GetPendingModerationItems', 'GetPendingModerationGameIcons', 'SetGameIconModerationStatus', 'SetAssetModerationStatus'];
                confQuickConfig('Asset Moderator', preset);
            }}>Asset Moderator</button>

            <button class="btn btn-dark ml-2" on:click={() => {
                const preset = ['SetGroupIconModerationStatus', 'GetPendingGroupIcons', 'GetAssetModerationDetails', 'GetPendingModerationItems', 'GetPendingModerationGameIcons', 'SetGameIconModerationStatus', 'SetAssetModerationStatus', 'ManageReports', 'GetGroupStatus', 'DeleteGroupStatus', 'GetGroupWall', 'DeleteGroupWallPost', 'GetAllAssetComments', 'GetAllUserStatuses', 'LockAndUnlockGroup', 'ResetDescription', 'ResetUsername', 'GetUserStatusHistory', 'DeleteUserStatus', 'GetUserCommentHistory', 'GetPreviousUsernames', 'DeleteUsername', 'DeleteComment', 'ResetAvatar', 'UnbanUser', 'BanUser', 'GetUsersList', 'GetUserDetailed'];
                confQuickConfig('Moderator', preset);
            }}>Moderator</button>

            <button class="btn btn-danger ml-2" on:click={() => {
                const preset = ["GetStats","GetAlert","SetAlert","CreateUser","GetPendingGroupIcons","GetAssetModerationDetails","GetPendingModerationItems","GetPendingModerationGameIcons","SetGameIconModerationStatus","SetAssetModerationStatus","SetGroupIconModerationStatus","GetGroupManageInfo","GetUserJoinCount","GetUsersList","GetUserDetailed","UnbanUser","BanUser","CreateMessage","GetAdminMessages","NullifyPassword","DestroyAllSessionsForUser","LockAccount","RegenerateAvatar","ResetAvatar","GetAdminLogs","GetUserBadges","GiveUserBadge","DeleteUserBadge","GiveUserRobux","GetUserCollectibles","RemoveUserItem","TrackItem","GiveUserItem","DeleteUser","GetPreviousUsernames","DeleteUsername","DeleteComment","RequestAssetReRender","GetProductDetails","SetAssetProduct","CreateAsset","CreateClothingAsset","CopyClothingFromRoblox","CreateAssetVersion","MigrateAssetFromRoblox","CreateGameForUser","RequestWebsiteUpdate","RunLottery","GetUserStatusHistory","DeleteUserStatus","GetUserCommentHistory","ManageFeatureFlags","GetUsersOnline","GetUsersInGame","GetUserTransactions","ResetUsername","ResetDescription","ManageApplications","ClearApplications","GetGroupWall","DeleteGroupWallPost","GetAllAssetComments","GetAllUserStatuses","LockAndUnlockGroup","GetGroupStatus","DeleteGroupStatus","ResetGroup","ManageReports","GetAllAssetOwners","GetDetailsFromThumbnail","SetPermissions","GetGameServers","MakeItemLimited","CreateAssetCopiedFromRoblox","CreateBundleCopiedFromRoblox","GetSaleHistoryForAsset","RefundAndDeleteFirstPartyAssetSale"];
                confQuickConfig('Owner/All', preset);
            }}>Owner/All</button>
        </div>
    </div>
</div>

{#if askForConf}
    <Confirm
        title={confTitle}
        message={confMsg}
        cb={confCb}
    />
{/if}