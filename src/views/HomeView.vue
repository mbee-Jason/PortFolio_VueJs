<template>
  <v-app id="home">
    <NavBar />
    <v-container fluid>
      <div class="head">
        <v-row>
          <v-col cols="5">
            <div style="position: relative" class="mt-16">
              <h1 class="text-grey">Hello,</h1>
              <h1 class="text-white">I'm John Doe.</h1>
              <span class="text-grey">Web & Android Developer</span> <br/>
              <v-btn title dark class="text-yellow mt-8" variant="outlined">Contact Me</v-btn>
            </div>
          </v-col>
          <v-col cols="2">
              <div style="position: absolute; z-index: 9999; bottom: 0px; margin-left: auto; margin-right: auto; left: 0; right: 0; text-align: center;">
                <v-icon style="cursor: pointer;">fas fa-angle-double-down</v-icon>
              </div>
          </v-col>
          <v-col cols="5">
            <div style="position: relative; z-index: 9999;" class="mt-16">
              <v-img src="p1-noBg.jpg" contain max-height="300"></v-img>
            </div>
          </v-col>
        </v-row>
      </div>
      <v-col cols="12" class="mt-16" id="about">
        <div>
          <v-row>
            <v-col cols="12" sm="6">
              <div class="egg">
                <v-img src="p2-noBg.png" max-height="500"></v-img>
              </div>
            </v-col>
            <v-col cols="12" sm="6">
              <h5 class="mt-16">About Me</h5>
              <div style="width: 120px;">
                <v-slider v-model="slider2" color="yellow" title="track-color">

                </v-slider>
              </div>
              <h4 class="mt-n4">I'm a creative web fullStack</h4>
              <h4>and android Developer</h4>
              <p class="text-grey">
                Lorem ipsum dolor sit amet consectetur adipisicing elit. Corporis optio, autem aspernatur illo dolores molestiae facere, dolorum commodi ex, doloribus esse a cumque ducimus consequatur. Eum ea suscipit numquam excepturi!
              </p>
              <br>
              <p class="text-grey">
                Lorem ipsum dolor sit amet consectetur adipisicing elit. Corporis optio, autem aspernatur illo dolores molestiae facere, dolorum commodi ex, doloribus esse a cumque ducimus consequatur. Eum ea suscipit numquam excepturi!
              </p>
              <v-btn tile dark color="yellow" class="mt-4">Download Resume</v-btn>
            </v-col>
          </v-row>
        </div>
      </v-col>
      <div class="text-center mt-4">
        <h2>What We Do</h2>
        <div style="width: 120px; margin: 0 auto;">
          <v-slider v-model="slider2" color="yellow" title="track-color"></v-slider>
        </div>
      </div>
      <v-col cols="12" class="padd" id="portfolio">
        <div class="first" id="project">
          <v-row>
            <v-col cols="12">
              <div class="child">
                <v-btn icon="fas fa-laptop" color="#fbdf2e" class="text-white"></v-btn>
                <h3 class="mt-3 mt-4">Web developer</h3>
                <p class="text-grey ml-3 mt-4 text-caption">
                  Lorem ipsum dolor sit amet.
                  <br>
                  Lorem, ipsum.
                </p>
              </div>
              <div class="child">
                <v-btn icon="fas fa-mobile-alt" color="#fbdf2e" class="text-white"></v-btn>
                <h3 class="mt-3 mt-4">Android developer</h3>
                <p class="text-grey ml-3 mt-4 text-caption">
                  Lorem ipsum dolor sit amet.
                  <br>
                  Lorem, ipsum.
                </p>
              </div>
              <div class="child">
                <v-btn icon="fas fa-code" color="#fbdf2e" class="text-white"></v-btn>
                <h3 class="mt-3 mt-4">Front-end developer</h3>
                <p class="text-grey ml-3 mt-4 text-caption">
                  Lorem ipsum dolor sit amet.
                  <br>
                  Lorem, ipsum.
                </p>
              </div>
              <div class="child">
                <v-btn icon="fas fa-code-branch" color="#fbdf2e" class="text-white"></v-btn>
                <h3 class="mt-3 mt-4">Back-end developer</h3>
                <p class="text-grey ml-3 mt-4 text-caption">
                  Lorem ipsum dolor sit amet.
                  <br>
                  Lorem, ipsum.
                </p>
              </div>
            </v-col>
          </v-row>
          <v-divider></v-divider>
        </div>
      </v-col>
      <v-col cols="12" sm="12" id="services">
        <div class="d-flex justify-center mb-6">
          <v-btn color="#f8df7e" class="mr-2">All</v-btn>
          <v-btn class="mr-2" variant="tonal">Web developer</v-btn>
          <v-btn class="mr-2" variant="tonal">Android developer</v-btn>
          <v-btn class="mr-2" variant="tonal">Front-end developer</v-btn>
          <v-btn variant="tonal">Back-end developer</v-btn>
        </div>
      </v-col>
      <v-col cols="12" class="imgHover">
        <v-row class="fill-height" align="center" justify="center">
          <template v-for="(item, i) in items" :key="i">
            <v-col cols="12" md="4">
              <v-hover v-slot="{isHovering, props}">
                <v-card :elevation="isHovering ? 12: 2" :class="{'on-hover' : isHovering}" v-bind="props">
                  <v-img :src="item.img" height="225px" cover></v-img>
                </v-card>
              </v-hover>
            </v-col>
          </template>
        </v-row>
      </v-col>
      <v-col cols="12" sm="12">
        <div class="d-flex justify-center mb-6">
          <v-btn color="#fbdf7e" class="mt-4
          ">Load more</v-btn>
        </div>
      </v-col>
      <v-col cols="12" id="page">
        <div class="pre">
          <v-row>
            <v-col cols="12" sm="4">
              <v-card class="mw-auto" max-width="344px" height="">
                <v-img src="P7.jpg" height="200px" cover></v-img>
                <v-card-title>We provide you the best</v-card-title>
                <v-card-subtitle>By Chris la Crasse | 18/10/25</v-card-subtitle>
                <v-card-text>
                  Lorem ipsum dolor sit amet consectetur adipisicing elit. Quibusdam reprehenderit temporibus a? Adipisci, iure molestias?
                </v-card-text>
              </v-card>
            </v-col>
            <v-col cols="12" sm="4">
              <v-card class="mw-auto" max-width="344px" height="">
                <v-img src="P11.jpg" height="200px" cover></v-img>
                <v-card-title>We provide you the best</v-card-title>
                <v-card-subtitle>By Jack Sparrow | 18/10/25</v-card-subtitle>
                <v-card-text>
                  Lorem ipsum dolor sit amet consectetur adipisicing elit. Quibusdam reprehenderit temporibus a? Adipisci, iure molestias?
                </v-card-text>
              </v-card>
            </v-col>
            <v-col cols="12" sm="4">
              <v-card class="mw-auto" max-width="344px" height="">
                <v-img src="P14.jpg" height="200px" cover></v-img>
                <v-card-title>We provide you the best</v-card-title>
                <v-card-subtitle>By Archi Andrews | 18/10/25</v-card-subtitle>
                <v-card-text>
                  Lorem ipsum dolor sit amet consectetur adipisicing elit. Quibusdam reprehenderit temporibus a? Adipisci, iure molestias?
                </v-card-text>
              </v-card>
            </v-col>
          </v-row>
        </div>
      </v-col>
      <v-col cols="12" id="blog">
        <div class="hire">
          <v-row>
            <v-col cols="12" sm="8">
              <h1 class="mt-9">Hire me for your awesome project</h1>
              <p class="text-grey">
                Lorem, ipsum dolor sit amet consectetur adipisicing elit. Nobis harum odit unde officia quam recusandae, assumenda, quaerat rem exercitationem id beatae veniam. Minima consequatur fuga sunt cupiditate voluptates incidunt iure.
              </p>
            </v-col>
            <v-col cols="12" sm="4">
              <v-btn color="#fedf7e" class="mt-15">Hire me</v-btn>
            </v-col>
          </v-row>
        </div>
      </v-col>
      <v-col cols="12" sm="12" class="px-16" id="contact">
        <v-row>
          <v-col cols="12" sm="4">
            <div class="child">
              <h1>Contact Into.</h1>
              <v-btn icon="fas fa-map-marker-alt" class="mt-10" variant="outlined"></v-btn><br>
              <span class="text-caption">Your Street SYO, Your area dream</span><br>
              <v-btn icon="fas fa-phone-alt" class="mt-10" variant="outlined"></v-btn><br>
              <span class="text-caption">00 229 01 00 00 00 00</span><br>
              <span class="text-caption">00 229 01 00 00 00 00</span><br>
              <v-btn icon="fas fa-envelope" class="mt-10" variant="outlined"></v-btn><br>
              <span class="text-caption">myemail@gmail.com</span><br>
              <span class="text-caption">my.otheremail@gmail.com</span><br>
            </div>
          </v-col>
          <v-col cols="12" sm="8">
            <h1 class="mt-8">Send your message</h1>
            <v-divider></v-divider>
            <span class="text-caption">
              Lorem, ipsum dolor sit amet consectetur adipisicing elit. Iure odit harum commodi ullam, nihil velit a mollitia officiis vel ut necessitatibus placeat molestias eaque animi aliquid laboriosam? Excepturi, eos commodi.
            </span>
            <v-row class="mt-10">
              <v-col cols="12" sm="6">
                <v-text-field label="Name" persistent-hint variant="outlined"></v-text-field>
              </v-col>
              <v-col cols="12" sm="6">
                <v-text-field label="Phone N°" persistent-hint variant="outlined"></v-text-field>
              </v-col>
            </v-row>
            <v-textarea label="Message" persistent-hint variant="outlined"></v-textarea>
            <v-btn color="#fedf7e" class="mt-2">Submit now</v-btn>

          </v-col>
        </v-row>
      </v-col>
    </v-container>
    <FooterView />
  </v-app>
</template>

<script>
import { defineComponent } from 'vue';

// Components
import NavBar from '../components/NavBar.vue';
import FooterView from '../components/FooterView.vue';

export default defineComponent({
  name: 'HomeView',
  names: 'FooterView',

  setup (){
    return{
      slider2: 50,
      items: [
        {img: "P1.jpg",},{img: "P2.jpg",},{img: "P3.jpg",},{img: "P4.jpg",},{img: "P5.jpg",},{img: "P6.jpg",}
      ],
    }
  },

  components: {
    NavBar,
    FooterView
  },
});
</script>

<style scoped>
.v-container{
  padding: 16px 0;

}

.head{
  position: relative;
  text-align: center;
  color: white;
  padding: 12px;
  margin-bottom: 6px;
  height: 400px;
  width: 100%;
}

.head:before{
  content: " ";
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  width: 50%;
  background: black;
  transform: skew(0deg, 6deg);

}

.head:after{
  content: " ";
  position: absolute;
  top: 0;
  right: 0;
  height: 100%;
  width: 50%;
  background: black;
  transform: skew(0deg, -6deg);

}

.egg{
  display: block;
  overflow: hidden;
  margin-left: 100px;
  margin-top: 50px;
  width: 350px;
  height: 300px;
  background-color: #fbdf7e;
  border-radius: 50% / 60% 60% 40% 40%;
}

.first{
  width: 100%;
  height: 280px;
  text-align: center;
  padding: 2rem 2rem;
}

.child{
  display: inline-block;
  padding: 2rem 1rem;
  vertical-align: middle;
  text-align: center;
  margin-right: 8px;
}

.imgHover{
  padding: 0px 200px;
}

.pre{
  width: 100%;
  min-height: 450px;
  text-align: center;
  padding: 0px 200px;
  background-color: #f5f5f5;
}

.hire{
  width: 100%;
  height: 200px;
  padding: 0px 200px;
  background-color: #e9e9e9;
  margin-top: -24px;
}
</style>
