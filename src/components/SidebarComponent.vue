<script>
// import router from '@/router';

// export default {
//     name: 'SidebarComponent'
// }
</script>

<template>
    <!-- ========================= NAVBAR COMPONENT ========================= -->
    <div class="flex flex-col justify-between gap-10 w-[20%] bg-white pb-6">
        <div class="flex flex-col gap-15 pl-10 pt-10 pb-6">
            <!-- Logo -->
            <router-link to="/">
                <img src="@/image_and_icons/logo/logo.svg" alt="Logo">
            </router-link>
            <!-- Links -->
            <div class="flex flex-col gap-12 text-[15px] text-[#B9C0DE]">
                <!-- <router-link to="/statistics" class="flex gap-[10px] items-center" href="#"><img src="@/image_and_icons/icons/puzzle.svg"
                        alt="">All games</router-link> -->
                <!-- <router-link to="/statistics" class="flex gap-[10px] items-center" href="#"><img src="@/image_and_icons/icons/radio.svg" alt="">
                    Live Games
                    <div class="relative flex justify-center">
                        <img class="absolut" src="@/image_and_icons/icons/live.svg" alt="">
                        <span class="absolute z-1 text-white text-[8px]/[190%]">LIVE</span>
                    </div>
                </router-link> -->
                <router-link to="/" class="flex items-center gap-[10px] text-[#1657FF] relative" href="#">
                    <img src="@/image_and_icons/icons/tv.svg" alt="">
                    Score
                    <div
                        class="absolute right-[-2px] w-[5px] h-[30px] bg-[#1657FF] rounded-[50px] shadow-[-2px_0px_10px_2px_#0038FF26]">
                    </div>
                </router-link>
                <router-link to="/statistics" class="flex gap-[10px] items-center" href="#"><img src="@/image_and_icons/icons/windows.svg"
                        alt="">Categories</router-link>
                <!-- <router-link to="/statistics" class="flex gap-[10px] items-center" href="#"><img src="@/image_and_icons/icons/camera.svg"
                        alt="">Video</router-link> -->
                <router-link to="/statistics" class="flex gap-[10px] items-center"><img src="@/image_and_icons/icons/statistics.svg"
                        alt="">Statistic</router-link>
            </div>
        </div>

        <!-- Upgrade Button -->
        <div class="flex flex-col items-center mx-6 pb-4 px-[10px] bg-[#EBEEFF] text-center rounded-4xl">
            <!-- img -->
            <div class="-mt-12">
                <img src="@/image_and_icons/images/lock.png" alt="">
            </div>
            <!-- header -->
            <div class="px-12">
                <span class="text-[#1B0031]">Upgrade to <span class="text-[#1657FF]">PRO</span> for more
                    features.</span>
            </div>
            <!-- button -->
            <a class="py-[18px] mt-4 bg-[#1657FF] w-full rounded-2xl text-white" href="#">Upgrade</a>
        </div>
    </div>
</template>