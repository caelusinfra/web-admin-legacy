<script lang="ts">
    import Permission from '../Permission.svelte';
    import moment from 'dayjs';
    import request from '../../lib/request';
    import Confirm from '../modal/Confirm.svelte';

    export let userId: string | number;
    let textView: 'Status' | 'Comments' = 'Status';

    let modalBody: string | undefined;
    let modalCb: (didClickYes: boolean) => void = () => {};
    let modalVisible: boolean = false;

    let errorMessage: string | undefined = undefined;

    // Reactively fetch data whenever userId or textView changes
    $: fetchUrl = textView === 'Status' 
        ? `/user/status-history?userId=${userId}` 
        : `/user/comment-history?userId=${userId}`;
        
    $: fetchPromise = request.get(fetchUrl);

    function handleDelete(item: any) {
        modalBody = `Confirm that you want to delete this content: ${item.status || item.comment}`;
        modalCb = (confirmed) => {
            if (confirmed) {
                const deleteUrl = textView === 'Status'
                    ? `/user/status?userId=${userId}&statusId=${item.id}`
                    : `/user/comment?userId=${userId}&commentId=${item.id}`;

                request
                    .delete(deleteUrl)
                    .then(() => {
                        window.location.reload();
                    })
                    .catch((err) => {
                        errorMessage = err.message;
                    });
            }
        };
        modalVisible = true;
    }
</script>

<div class="row">
    <div class="col-12 mt-4">
        {#if modalVisible}
            <Confirm
                title="Confirm"
                message={modalBody}
                cb={(e) => {
                    modalVisible = false;
                    modalCb(e);
                }}
            />
        {/if}
        
        {#if errorMessage !== undefined}
            <p class="text-danger mt-4 mb-4">{errorMessage}</p>
        {/if}

        <div class="btn-group">
            <Permission p="GetUserStatusHistory">
                <button 
                    class={textView === "Status" ? "btn btn-primary" : "btn btn-primary"} 
                    on:click|preventDefault={() => textView = 'Status'}
                >
                    Status
                </button>
            </Permission>
            <Permission p="GetUserCommentHistory">
                <button 
                    class={textView === "Comments" ? "btn btn-primary" : "btn btn-primary"} 
                    on:click|preventDefault={() => textView = 'Comments'}
                >
                    Comments
                </button>
            </Permission>
        </div>
    </div>

    {#await fetchPromise then response}
        {#if response && response.data}
            {#each response.data as item}
                <div class="col-12">
                    <div class="card card-body mt-2">
                        <small class="text-muted mb-1">
                            {moment(item.created_at || item.createdAt).format("MMM DD YYYY, h:mm A")}
                        </small>
                        
                        <!-- Fixed: Actually displaying the status text or comment body -->
                        <p class="mb-2">{item.status || item.comment || ''}</p>
                        
                        <div class="row">
                            <div class="col-6 col-lg-3">
                                <button 
                                    class="btn btn-danger btn-sm" 
                                    on:click|preventDefault={() => handleDelete(item)}
                                >
                                    Delete
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            {/each}
        {/if}
    {/await}
</div>