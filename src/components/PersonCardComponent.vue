<script>
export default {
    props: {
        cardClass: {
            type: String,
            default: ''
        }
    }
}
</script>

<template>
    <!-- ========================= PERSON CARD COMPONENT ========================= -->
    <div class="w-full relative">
        <!-- Person img -->
        <div class="absolute z-1488 right-0">
            <img src="@/image_and_icons/images/person_pic.png" alt="">
        </div>
        <!-- purple-bg -->
        <div class="w-full absolute">
            <img class="w-full h-48 rounded-tr-[30px] rounded-tl-[30px]" src="@/image_and_icons/images/purple-bg.png" alt="">
        </div>
        <!-- Card Content -->
        <div :class="['flex flex-col gap-12 bg-white py-11 pl-6 rounded-[30px]', cardClass]">
            <!-- Header and flag -->
            <div class="z-1 flex flex-col text-white gap-[10px]">
                <!-- header -->
                <div class="text-[30px]/[150%] font-bold">
                    <span>Anindita <br> Rahmawati</span>
                </div>
                <!-- flag -->
                <div>
                    <span class="flex gap-[10px]">
                        <img src="@/image_and_icons/icons/indonesia_flag.png" alt="">
                        Indonesia
                    </span>
                </div>
            </div>
            <!-- Person Information -->
            <div class="flex flex-col gap-5">
                <!-- header and avatar -->
                <div class="flex flex-col gap-2">
                    <!-- header -->
                    <div class="text-[15px] text-[#121212] font-semibold">
                        <span class="tracking-[0.5px]">Biography</span>
                    </div>
                    <!-- avatar -->
                    <div>
                        <img src="@/image_and_icons/images/anidinta_mini.png" alt="">
                    </div>
                </div>

                <!-- information -->
                <div>
                    <ul class="flex flex-col gap-[10px] text-xs text-[#121212]">
                        <li>Age: 27</li>
                        <li>Birth : 24 - 02 - 1993</li>
                        <li>Sex : Women</li>
                        <li>WTA : 10.</li>
                    </ul>
                </div>

                <!-- Social Media -->
                <div class="flex flex-col gap-[10px]">
                    <div class="text-[#121212] text-xs font-semibold">
                        <span>Social Media</span>
                    </div>
                    <div>
                        <a href="#"><i class="fa-brands fa-twitter text-[#BACCFD]"></i></a>
                        <a href="#" class=""><i class="fa-brands fa-facebook text-[#BACCFD]"></i></a>
                    </div>
                </div>
            </div>
        </div>
        <slot></slot>
    </div>
</template>