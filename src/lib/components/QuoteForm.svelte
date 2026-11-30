<script>
    const TO_EMAIL = 'jim@atnipconstruction.com';
    const projectTypes = ['Residential', 'Barns', 'Commercial'];

    export let contact = false;

    let name = '';
    let phone = '';
    let projectType = '';

    function handleSubmit(e) {
        e.preventDefault();

        const subject = `Project inquiry: ${projectType} (${name})`;
        const body = [
            'Hi Atnip Construction,',
            '',
            "I'd like to get started on a project.",
            '',
            `Name: ${name}`,
            `Phone: ${phone}`,
            `Project type: ${projectType}`,
            '',
            'Project details:',
            ''
        ].join('\r\n');

        window.location.href =
            `mailto:${TO_EMAIL}` +
            `?subject=${encodeURIComponent(subject)}` +
            `&body=${encodeURIComponent(body)}`;
    }
</script>

<form class="quoteForm" onsubmit={handleSubmit}>
    <input type="text" placeholder="Name" aria-label="Name" autocomplete="name" bind:value={name} required />
    <input type="tel" placeholder="Phone" aria-label="Phone" autocomplete="tel" bind:value={phone} required />
    <select aria-label="Project Type" bind:value={projectType} required>
        <option value="" disabled>Project Type</option>
        {#each projectTypes as t}
            <option value={t}>{t}</option>
        {/each}
    </select>
    <button type="submit" class:contact class="btn">LET'S BUILD</button>
</form>

<style>
    .quoteForm {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 0.75rem;
        width: 100%;
    }

    .quoteForm input,
    .quoteForm select {
        box-sizing: border-box;
        width: 100%;
        padding: 0.9rem 1rem;
        border: 1px solid var(--navOutline);
        background-color: var(--bg);
        color: var(--txtB);
        font: inherit;
        font-size: 1rem;
    }

    .quoteForm select {
        appearance: none;
        padding-right: 2.75rem;
        background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 8'%3E%3Cpath d='M1 1.5l5 5 5-5' fill='none' stroke='%23333' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
        background-repeat: no-repeat;
        background-position: right 1rem center;
        background-size: 0.75rem;
    }

    .quoteForm select:invalid {
        color: var(--txtB3);
    }

    .quoteForm input:focus,
    .quoteForm select:focus {
        outline: 2px solid var(--main4);
        outline-offset: 1px;
    }

    .quoteForm .btn {
            display: inline-block;
            background: var(--main);
            border: none;
            cursor: pointer;
            font: inherit;
            font-weight: 600;
    }

    .quoteForm .btn:hover {
        background: var(--mainAlt);
    }

    .quoteForm .contact {
        background: none;
        outline: 2px solid white;
        outline-offset: -2px;
    }
    .quoteForm .contact:hover {
        background: white;
        color: var(--txtB);
    }

    @media (max-width: 768px) {
        .quoteForm {
            grid-template-columns: 1fr;
        }
    }
</style>
