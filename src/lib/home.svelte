
<script lang="ts">
    import * as Sidebar from '#lib/components/ui/sidebar';
    import {
        Home,
        FolderKanban,
        ChartNoAxesCombined,
        Settings,
        Users,
        CircleHelp,
        LogOut,
        Command
    } from 'lucide-svelte';

    let activeItem = $state('Dashboard');

    const menuItems = [
        { title: 'Dashboard', icon: Home },
        { title: 'Projects', icon: FolderKanban },
        { title: 'Analytics', icon: ChartNoAxesCombined },
        { title: 'Team', icon: Users }
    ];
</script>

<Sidebar.Provider>
    <Sidebar.Root>
        <!-- Logo -->
        <Sidebar.Header>
            <div class="flex items-center gap-3 px-3 py-4">
                <div class="flex size-9 items-center justify-center rounded-lg bg-primary text-primary-foreground">
                    <Command size={20} />
                </div>
                <div>
                    <h2 class="font-bold">Workspace</h2>
                    <p class="text-xs text-muted-foreground">Management</p>
                </div>
            </div>
        </Sidebar.Header>

        <!-- Navigation -->
        <Sidebar.Content>
            <Sidebar.Group>
                <Sidebar.GroupLabel>Platform</Sidebar.GroupLabel>

                <Sidebar.GroupContent>
                    <Sidebar.Menu>
                        {#each menuItems as item}
                            <Sidebar.MenuItem>
                                <Sidebar.MenuButton
                                    isActive={activeItem === item.title}
                                    onclick={() => activeItem = item.title}
                                    tooltip={item.title}
                                >
                                    <item.icon size={18} />
                                    <span>{item.title}</span>
                                </Sidebar.MenuButton>
                            </Sidebar.MenuItem>
                        {/each}
                    </Sidebar.Menu>
                </Sidebar.GroupContent>
            </Sidebar.Group>

            <Sidebar.Group>
                <Sidebar.GroupLabel>Other</Sidebar.GroupLabel>

                <Sidebar.GroupContent>
                    <Sidebar.Menu>
                        <Sidebar.MenuItem>
                            <Sidebar.MenuButton
                                isActive={activeItem === 'Settings'}
                                onclick={() => activeItem = 'Settings'}
                                tooltip="Settings"
                            >
                                <Settings size={18} />
                                <span>Settings</span>
                            </Sidebar.MenuButton>
                        </Sidebar.MenuItem>

                        <Sidebar.MenuItem>
                            <Sidebar.MenuButton
                                isActive={activeItem === 'Help'}
                                onclick={() => activeItem = 'Help'}
                                tooltip="Help"
                            >
                                <CircleHelp size={18} />
                                <span>Help</span>
                            </Sidebar.MenuButton>
                        </Sidebar.MenuItem>
                    </Sidebar.Menu>
                </Sidebar.GroupContent>
            </Sidebar.Group>
        </Sidebar.Content>

        <!-- User profile -->
        <Sidebar.Footer>
            <Sidebar.Menu>
                <Sidebar.MenuItem>
                    <Sidebar.MenuButton tooltip="User profile">
                        <Users size={18} />
                        <div class="flex flex-col items-start">
                            <span class="font-medium">Sanjay</span>
                            <span class="text-xs text-muted-foreground">Developer</span>
                        </div>
                    </Sidebar.MenuButton>
                </Sidebar.MenuItem>
            </Sidebar.Menu>
        </Sidebar.Footer>
    </Sidebar.Root>

    <!-- Main content -->
    <Sidebar.Inset>
        <header class="flex h-14 items-center gap-3 border-b px-5">
            <Sidebar.Trigger />
            <h1 class="font-semibold">{activeItem}</h1>
        </header>

        <main class="p-6">
            <h1 class="text-2xl font-bold">{activeItem}</h1>
            <p class="mt-2 text-muted-foreground">
                Welcome to your {activeItem.toLowerCase()} page.
            </p>
        </main>
    </Sidebar.Inset>
</Sidebar.Provider>

