<script lang="ts">
	import { deletePet as deletePetApi, getPets } from '$lib/api/pet/PetController';
	import { getPetTypes } from '$lib/api/pet-type/PetTypeController';
	import { getOwners } from '$lib/api/owner/OwnerController';
	import type { OwnerResponse, PetResponse, PetTypeResponse } from '$lib/api/models';
	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';
	import { Badge } from '$lib/components/ui/badge';
	import * as Select from '$lib/components/ui/select';
	import * as Table from '$lib/components/ui/table';
	import * as Dialog from '$lib/components/ui/dialog';
	import { PawPrint, Plus, Search, Calendar, User, Trash2 } from 'lucide-svelte';
	import { toast } from 'svelte-sonner';

	let pets = $state<PetResponse[]>([]);
	let petTypes = $state<PetTypeResponse[]>([]);
	let owners = $state<OwnerResponse[]>([]);
	let loading = $state(true);
	let searchQuery = $state('');
	let ownerQuery = $state('');
	let selectedTypeId = $state('all');
	let deleteDialogOpen = $state(false);
	let deleting = $state(false);
	let petToDelete = $state<PetResponse | null>(null);

	let selectedType = $derived(petTypes.find((type) => type.id.toString() === selectedTypeId));
	let ownerNames = $derived(
		new Map(owners.map((owner) => [owner.id, `${owner.firstName} ${owner.lastName}`]))
	);

	let filteredPets = $derived(() => {
		const petNameQuery = searchQuery.trim().toLowerCase();
		const petOwnerQuery = ownerQuery.trim().toLowerCase();

		return pets.filter((pet) => {
			const matchesName = !petNameQuery || pet.name?.toLowerCase().includes(petNameQuery);
			const matchesType = selectedTypeId === 'all' || pet.type?.id?.toString() === selectedTypeId;
			const ownerName = getOwnerName(pet);
			const matchesOwner = !petOwnerQuery || ownerName.toLowerCase().includes(petOwnerQuery);

			return matchesName && matchesType && matchesOwner;
		});
	});

	async function loadData() {
		loading = true;
		try {
			const [petsData, typesData, ownersData] = await Promise.all([
				getPets(),
				getPetTypes(),
				getOwners()
			]);
			pets = petsData;
			petTypes = typesData;
			owners = ownersData;
		} catch (err) {
			toast.error('Failed to load pets');
			console.error('Error loading pets:', err);
		} finally {
			loading = false;
		}
	}

	function confirmDelete(pet: PetResponse) {
		petToDelete = pet;
		deleteDialogOpen = true;
	}

	async function deletePet() {
		if (!petToDelete?.id) return;

		deleting = true;
		try {
			await deletePetApi(petToDelete.id);
			pets = pets.filter((pet) => pet.id !== petToDelete?.id);
			toast.success('Pet deleted successfully');
		} catch (err) {
			toast.error('Failed to delete pet');
			console.error('Error deleting pet:', err);
		} finally {
			deleting = false;
			deleteDialogOpen = false;
			petToDelete = null;
		}
	}

	function formatDate(dateStr: string | undefined): string {
		if (!dateStr) return 'Unknown';
		return new Date(dateStr).toLocaleDateString('en-US', {
			year: 'numeric',
			month: 'short',
			day: 'numeric'
		});
	}

	function hasFilters(): boolean {
		return !!searchQuery.trim() || !!ownerQuery.trim() || selectedTypeId !== 'all';
	}

	function getOwnerName(pet: PetResponse): string {
		return pet.ownerName || ownerNames.get(pet.ownerId) || `Owner #${pet.ownerId}`;
	}

	$effect(() => {
		loadData();
	});
</script>

<svelte:head>
	<title>Pets | VetHub</title>
</svelte:head>

<div class="container mx-auto px-4 py-8">
	<div class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
		<div class="flex items-center gap-3">
			<div class="flex h-12 w-12 items-center justify-center rounded-lg bg-primary/10">
				<PawPrint class="h-6 w-6 text-primary" />
			</div>
			<div>
				<h1 class="text-2xl font-bold text-foreground">Pets</h1>
				<p class="text-sm text-muted-foreground">Look up patients across all owners</p>
			</div>
		</div>
		<Button href="/pets/new" class="gap-2">
			<Plus class="h-4 w-4" />
			Add Pet
		</Button>
	</div>

	<div class="mb-6 grid gap-4 lg:grid-cols-[minmax(0,1fr)_220px_minmax(0,1fr)]">
		<div class="relative">
			<Search class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
			<Input
				type="search"
				placeholder="Search by pet name..."
				bind:value={searchQuery}
				class="pl-10"
			/>
		</div>

		<Select.Root type="single" value={selectedTypeId} onValueChange={(value) => (selectedTypeId = value || 'all')}>
			<Select.Trigger class="w-full">
				{selectedType?.name ?? 'All Types'}
			</Select.Trigger>
			<Select.Content>
				<Select.Item value="all">All Types</Select.Item>
				{#each petTypes as petType (petType.id)}
					<Select.Item value={petType.id.toString()}>{petType.name}</Select.Item>
				{/each}
			</Select.Content>
		</Select.Root>

		<div class="relative">
			<User class="absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-muted-foreground" />
			<Input
				type="search"
				placeholder="Filter by owner..."
				bind:value={ownerQuery}
				class="pl-10"
			/>
		</div>
	</div>

	{#if loading}
		<div class="card p-12 text-center">
			<div class="mx-auto mb-4 h-8 w-8 animate-spin rounded-full border-4 border-primary border-t-transparent"></div>
			<p class="text-muted-foreground">Loading pets...</p>
		</div>
	{:else if filteredPets().length === 0}
		<div class="card p-12 text-center">
			<PawPrint class="mx-auto mb-4 h-12 w-12 text-muted-foreground/50" />
			{#if hasFilters()}
				<p class="text-muted-foreground">No pets match the current filters</p>
			{:else}
				<p class="text-muted-foreground">No pets registered yet</p>
				<Button href="/pets/new" class="mt-4 gap-2">
					<Plus class="h-4 w-4" />
					Add First Pet
				</Button>
			{/if}
		</div>
	{:else}
		<div class="card overflow-hidden">
			<Table.Root>
				<Table.Header>
					<Table.Row>
						<Table.Head>Name</Table.Head>
						<Table.Head>Type</Table.Head>
						<Table.Head>Birth Date</Table.Head>
						<Table.Head>Owner</Table.Head>
						<Table.Head class="w-[160px]">Actions</Table.Head>
					</Table.Row>
				</Table.Header>
				<Table.Body>
					{#each filteredPets() as pet (pet.id)}
						<Table.Row class="hover:bg-muted/50">
							<Table.Cell>
								<a href="/pets/{pet.id}" class="font-medium text-foreground hover:text-primary">
									{pet.name}
								</a>
							</Table.Cell>
							<Table.Cell>
								<Badge variant="secondary">{pet.type?.name ?? 'Unknown type'}</Badge>
							</Table.Cell>
							<Table.Cell>
								<div class="flex items-center gap-2 text-sm text-muted-foreground">
									<Calendar class="h-3.5 w-3.5" />
									{formatDate(pet.birthDate)}
								</div>
							</Table.Cell>
							<Table.Cell>
				<a href="/owners/{pet.ownerId}" class="text-sm text-foreground hover:text-primary">
					{getOwnerName(pet)}
				</a>
							</Table.Cell>
							<Table.Cell>
								<div class="flex gap-2">
									<Button variant="ghost" size="sm" href="/pets/{pet.id}">View</Button>
									<Button variant="ghost" size="sm" onclick={() => confirmDelete(pet)} aria-label="Delete {pet.name}">
										<Trash2 class="h-4 w-4" />
									</Button>
								</div>
							</Table.Cell>
						</Table.Row>
					{/each}
				</Table.Body>
			</Table.Root>
		</div>
		<p class="mt-4 text-sm text-muted-foreground">
			Showing {filteredPets().length} of {pets.length} pets
		</p>
	{/if}
</div>

<Dialog.Root bind:open={deleteDialogOpen}>
	<Dialog.Content>
		<Dialog.Header>
			<Dialog.Title>Delete Pet</Dialog.Title>
			<Dialog.Description>
				Are you sure you want to delete {petToDelete?.name}? This will also delete all visit records. This action cannot be undone.
			</Dialog.Description>
		</Dialog.Header>
		<Dialog.Footer>
			<Button variant="outline" onclick={() => (deleteDialogOpen = false)} disabled={deleting}>
				Cancel
			</Button>
			<Button variant="destructive" onclick={deletePet} disabled={deleting}>
				{deleting ? 'Deleting...' : 'Delete'}
			</Button>
		</Dialog.Footer>
	</Dialog.Content>
</Dialog.Root>
