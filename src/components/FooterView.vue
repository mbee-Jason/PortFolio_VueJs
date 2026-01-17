<template>
    <v-footer>
        <v-card elevation="0" rounded="0" width="100%" class="bg-grey text-center">
            <v-card-text>
                <v-btn class="mr-4" icon="fas fa-comment" variant="plain" color="white"></v-btn>
                <v-btn class="mr-4" icon="fas fa-university" variant="plain" color="white"></v-btn>
                <v-btn class="mr-4" icon="fas fa-wifi" variant="plain" color="white"></v-btn>
                <v-btn class="mr-4" icon="fas fa-podcast" variant="plain" color="white"></v-btn>
            </v-card-text>
            <v-card-text class="text-white">@{{ new Date().getFullYear() }} <strong>AAE MBEEJ all right</strong></v-card-text>
        </v-card>
    </v-footer>
</template>

<script>
export default{

}
</script>

<style>
.v-footer{
    padding: 0 !important;
}
</style>