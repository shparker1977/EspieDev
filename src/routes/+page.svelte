<script>
  let counter=$state(0)
</script>

<div class="flex flex-col h-screen w-screen justify-center items-center">
    <div>
        <button class="btn preset-filled-primary-500"
            onclick={() => counter ++}>Click Me!</button>
    </div>
    <div class="card m-10 w-full max-w-md preset-filled-surface-100-900 p-4 text-center">
        <p>Button Clicked {counter} times.</p>
    </div>
</div>